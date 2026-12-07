# ADR-001: AWS como plataforma e Terraform para infraestrutura como código

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

Hoje a plataforma é executada com Docker Compose, e a operação de todos os componentes (orquestrador, armazenamento de objetos, banco de dados, BI e observabilidade) é responsabilidade do próprio projeto. Os ADRs legados já anteviam uma evolução para a AWS.

## Decisão

Migrar a plataforma para a **AWS**, com toda a infraestrutura definida em **Terraform**.

- **Por que AWS:** oferece serviços gerenciados para os componentes que hoje operamos, o que reduz o esforço de manutenção.
- **Por que Terraform:** a infraestrutura fica declarativa, versionada junto com o código e revisável antes de ser aplicada (`plan`), com módulos reutilizáveis entre ambientes.

Diretrizes para as demais decisões da migração:

- Priorizar serviços gerenciados.
- Considerar o custo em cada escolha.
- Minimizar a reescrita de software na primeira versão.
- Não reduzir nenhuma garantia atual contra perda de dados.

Região: **`us-east-1`**, por custo.

Backend do Terraform: **Amazon S3**, com bloqueio de estado. Motivo: estado remoto, durável e gerenciado, e o bloqueio impede duas aplicações simultâneas.

Serviços transversais, usados por todos os componentes:

| Serviço | Uso | Motivo |
|---|---|---|
| SSM Parameter Store | Configurações não sensíveis, incluindo os schemas e as suítes de expectations | Configuração central e gerenciada, alterável sem redeployment |
| Secrets Manager | Credenciais e tokens | Segredos fora de arquivos e imagens, com suporte a rotação |
| IAM roles | Permissões de cada task e função | Sem chaves de longa duração para guardar ou rotacionar |
| CloudWatch Logs | Logs de todos os componentes, retidos por 90 dias | Coleta gerenciada dos logs JSON em `stdout` |
| ECR | Imagens de container | Registro gerenciado, com acesso controlado por IAM |

## Alternativas consideradas e descartadas

- **Permanecer auto-hospedado:** mantém todo o esforço de operação conosco.
- **Outro provedor de nuvem:** não houve avaliação detalhada; os ADRs legados já apontavam para a AWS.
- **CloudFormation:** específico da AWS e mais verboso.
- **AWS CDK:** acrescenta uma camada de programação para gerar CloudFormation.
- **Criação manual pelo console:** não é reproduzível nem revisável.
- **Estado local do Terraform:** fica preso a uma máquina, sem bloqueio, e pode ser perdido.
- **Região `sa-east-1`:** latência menor até a SPTrans, mas preços mais altos.
- **Arquivos `.env` e Airflow Variables e Connections para configuração:** os primeiros espalham segredos em arquivos; os segundos deixam de existir sem o Airflow.

## Consequências

**Positivo:**
- Menos componentes para operar e atualizar.
- Ambientes reproduzíveis.

**Negativo / Tradeoffs:**
- Dependência de serviços específicos da AWS.
- Custo mensal recorrente.
- Latência até a API da SPTrans maior do que em `sa-east-1`.
- O estado do Terraform pode conter dados sensíveis, então o acesso ao bucket precisa ser restrito. O bucket precisa existir antes do primeiro uso do backend.
- O `pipeline_configurator` precisa de um novo carregador para o Parameter Store e o Secrets Manager.
- Um parâmetro padrão aceita até 4 KB. Os dois maiores arquivos do `transformlivedata` só cabem minificados (2,0 KB e 3,4 KB).
