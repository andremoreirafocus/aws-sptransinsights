# ADR-002: Serviço de ingestão em ECS Fargate com buffer em EFS

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

O sistema infere o início e o fim das viagens a partir de capturas de posição regularmente espaçadas, portanto o intervalo de ingestão precisa ser preciso. A API da SPTrans expõe apenas as posições atuais: uma captura perdida não pode ser recuperada.

Hoje o `extractloadlivedata` é um container com APScheduler e um buffer persistente em disco local ([ADR legado 0002](../legacy/adr/0002-microservico-extracao-apscheduler.md)). Na migração para a AWS, as garantias atuais não podem ser reduzidas e a reescrita na primeira versão deve ser mínima.

## Decisão

Manter o serviço como está e executá-lo no **Amazon ECS Fargate**, com o buffer persistente no **Amazon EFS**.

- **Por que ECS Fargate:** é um processo de longa duração, dono do próprio relógio, o que um intervalo preciso exige. Um serviço ECS substitui o `restart: always`, sem instâncias ou cluster para administrar.
- **Por que EFS:** o armazenamento de uma task Fargate é efêmero. O EFS preserva o buffer quando a task é substituída ou uma zona de disponibilidade falha. Como o buffer existe para quando o S3 está inacessível, ele precisa ser independente do S3.

Decisões decorrentes:

- **Notificação:** o código de notificação precisa mudar de gravar em uma fila no banco de dados para enviar uma mensagem ao Amazon SQS, pois o SQS substitui a fila no banco. A retentativa das solicitações pendentes é mantida, para que nenhuma se perca enquanto o SQS estiver inacessível.
- **Cache de pendências:** assume-se que o `diskcache` (SQLite) não é adequado ao EFS, pois bloqueios e write-ahead log do SQLite não são confiáveis em sistemas de arquivos de rede. Ele será substituído atrás de `src/infra/cache.py`, para que os serviços não mudem. A implementação será escolhida durante o desenvolvimento.
- **Deployments:** não podem perder capturas, e apenas um extrator pode estar ativo, pois dois gravariam os mesmos nomes de arquivo e drenariam o mesmo buffer. O ECS mantém a task antiga e a nova em paralelo, e o serviço garante que só uma trabalhe. O mecanismo será definido durante o desenvolvimento.
- **Rede:** a task usa IP público em sub-rede pública, sem NAT Gateway, porque a API da SPTrans não tem lista de IPs permitidos.

- **Retenção de logs:** 90 dias, configurada no log group do CloudWatch via Terraform (`retention_in_days`). Motivo: permite observar tendências de erros ao longo de alguns meses, acompanha a retenção de 90 dias da `trip_facts` e tem custo desprezível. Sem essa configuração, os logs nunca expiram.

## Alternativas consideradas e descartadas

- **EventBridge Scheduler + Lambda:** a invocação é assíncrona, sem garantia de horário de início, e o intervalo mínimo é de 1 minuto.
- **EC2:** teríamos que provisionar, atualizar e monitorar a máquina virtual que executa o container, justamente o trabalho de manutenção que a migração pretende eliminar.
- **EKS:** acrescentaria um cluster Kubernetes para operar, com um control plane que custa cerca de US$ 74 por mês, apenas para executar um único container.
- **Armazenamento efêmero da task:** reduziria uma garantia existente.
- **EBS:** restrito a uma zona de disponibilidade e não é reanexado automaticamente a uma task substituta.

## Consequências

**Positivo:**
- O código do serviço permanece quase inalterado.
- O buffer sobrevive à substituição da task.
- Os logs JSON em `stdout` seguem para o CloudWatch Logs sem mudança de contrato.

**Negativo / Tradeoffs:**
- Quatro mudanças de código no serviço: o cliente de armazenamento de objetos (MinIO para S3, restrito à camada `infra/`, com IAM task role no lugar de chaves estáticas), a notificação via SQS, a substituição do cache e o controle de extrator único.
- Capturas não feitas enquanto uma task com falha é substituída são perdidas.
- Custo estimado em `us-east-1`: cerca de US$ 15,91 por mês: task ECS US$ 9,18, IPv4 público US$ 3,72, EFS US$ 1,20, mensagens SQS US$ 0,40, S3 US$ 1,16 e CloudWatch Logs US$ 0,25 (cálculos abaixo).

### Cálculo do custo da task ECS Fargate

Premissas: uma task Linux x86 com 0,25 vCPU e 0,5 GB, ligada 24 horas por dia em um mês de 31 dias (744 horas).

- vCPU: 0,25 x 744 h x US$ 0,04048 = US$ 7,53
- Memória: 0,5 GB x 744 h x US$ 0,004445 = US$ 1,65
- **Total: US$ 9,18 por mês**

O tamanho da task ainda não foi medido. Preços do Fargate obtidos de fontes de terceiros, a confirmar na página oficial da AWS.

### Cálculo do custo do IPv4 público

- 1 endereço x 744 h x US$ 0,005 = **US$ 3,72 por mês**

### Cálculo do custo do EFS

Premissas: compressão habilitada (`DATA_COMPRESSION_ON_SAVE="true"`), arquivo médio de 300 KB, um arquivo por minuto, cada arquivo gravado uma vez e lido uma vez, modo Elastic Throughput.

- Volume: 1.440 x 31 = 44.640 arquivos por mês x 300 KB = 13,4 GB
- Gravação: 13,4 GB x US$ 0,06 = US$ 0,80
- Leitura: 13,4 GB x US$ 0,03 = US$ 0,40
- Armazenamento: os arquivos são removidos após o upload, portanto é desprezível. Um dia inteiro sem S3 acumula 0,43 GB (no máximo US$ 0,13)
- **Total: cerca de US$ 1,20 por mês**

Não inclui as entradas de cache e as listagens de diretório. Preços obtidos de fontes de terceiros, a confirmar na página oficial da AWS.

### Cálculo do custo das mensagens SQS

Premissas: fila FIFO entre a ingestão e o `transformlivedata`, uma mensagem por minuto, menor que 64 KB (uma requisição cada), sem lotes e sem retentativas, US$ 0,50 por milhão de requisições.

- Mensagens: 1.440 x 31 = 44.640 por mês
- Envio pelo serviço de ingestão: 44.640 requisições
- Recebimento e exclusão pelo consumidor: 2 x 44.640 = 89.280 requisições
- Consultas à fila vazia pelo consumidor (pior caso, 5 long polls simultâneos de 20 s): 5 x 3 x 44.640 = 669.600 requisições
- **Total: 803.520 requisições = US$ 0,40 por mês**

O total fica abaixo da franquia gratuita de 1 milhão de requisições por mês, que é compartilhada por todas as filas e por isso não foi descontada. O número de long polls depende do consumidor e não foi verificado. Preços obtidos de fontes de terceiros.

### Cálculo do custo do S3

Premissas: camada raw no S3 Standard, um arquivo comprimido de 300 KB por minuto, um PUT na ingestão e um GET na transformação por arquivo.

- PUT: 44.640 x US$ 0,005 por 1.000 = US$ 0,22
- GET: 44.640 x US$ 0,0004 por 1.000 = US$ 0,02
- Armazenamento: 3 meses x 13,4 GB = 40,2 GB x US$ 0,023 = US$ 0,92
- **Total: US$ 1,16 por mês, com 3 meses de dados**

Os dados raw são mantidos e passam para uma classe de armazenamento mais fria após cerca de 90 dias, para reduzir o custo sem perder o histórico. O backfill de dados mais antigos é um processo manual até que automatizá-lo compense, o que não é esperado. O cálculo considera os 3 meses em S3 Standard; o custo dos dados mais antigos não está incluído, pois a classe ainda não foi escolhida. Preços obtidos de fontes de terceiros.

### Cálculo do custo do CloudWatch Logs

Premissas: classe Standard, logs em nível INFO mantidos por 90 dias, e 8.593 bytes em 24 linhas por execução, medidos em uma única execução registrada em `extractloadlivedata.log`. Cada evento soma 26 bytes de overhead na cobrança.

- Logs: 44.640 execuções x 8.593 bytes = 0,38 GB
- Overhead: 44.640 x 24 x 26 bytes = 0,03 GB
- Ingestão: 0,41 GB x US$ 0,50 = US$ 0,21
- Armazenamento: 3 meses x 0,41 GB x US$ 0,03 = US$ 0,04
- **Total: US$ 0,25 por mês**

Execuções com falhas e retentativas geram mais logs. A franquia gratuita de 5 GB é compartilhada e não foi descontada. Preços obtidos de fontes de terceiros.

### Cálculo do custo total

| Item | Custo mensal (US$) |
|---|---|
| Task ECS Fargate | 9,18 |
| IPv4 público | 3,72 |
| EFS | 1,20 |
| Mensagens SQS | 0,40 |
| S3 (com 3 meses de dados) | 1,16 |
| CloudWatch Logs | 0,25 |
| **Total** | **15,91** |
