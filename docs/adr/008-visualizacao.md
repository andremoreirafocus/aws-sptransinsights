# ADR-008: Visualização

**Data:** 2026-12-09  
**Status:** Proposto

## Contexto

Hoje os dashboards são servidos por um Metabase auto-hospedado, escolhido no [ADR legado 0012](../legacy/adr/0012-migracao-do-power-bi-para-metabase-self-hosted.md). O dashboard `SPTrans Insights` tem 14 cards e 5 filtros, todos escritos como SQL sobre a camada refined, e um mapa ao vivo da frota, que mostrava 11.197 veículos na captura de tela documentada. O Metabase o atualiza a cada minuto. Os dashboards operacionais estão em um Grafana separado, que lê o Loki; eles estão fora deste ADR.

Na nova arquitetura, os dashboards leem do banco refined, que é privado da VPC.

**Requisitos**
- Uma experiência para usuários de negócio: construir e explorar sem SQL, filtrar e detalhar um dashboard.
- Mapa ao vivo de cerca de 11.200 veículos, atualizado a cada minuto ou dois.
- Ler o banco refined por uma conexão privada.
- Os 14 cards e os 5 filtros do dashboard atual, com uma reescrita mínima na primeira versão.

## Decisão

Executar o **Metabase**, a ferramenta usada hoje, como um serviço no **Amazon ECS Fargate**, atrás de um load balancer.

Esta é uma exceção à preferência por serviços gerenciados. Motivos:

- **Experiência para usuários de negócio:** é a ferramenta que os usuários já conhecem, e as alternativas gerenciadas comparadas não a igualam para esse público.
- **Mapa ao vivo:** ele já funciona com cerca de 11.200 veículos e atualização a cada minuto.
- **Reescrita mínima:** os cards, os filtros, os 10 arquivos SQL e os scripts de provisionamento são aproveitados.
- **Custo e viabilidade da alternativa gerenciada:** seu mapa ao vivo exige preço por capacidade, que custa várias vezes mais, exige código nosso e pode não estar disponível (ver a comparação).

### Banco de aplicação

O Metabase guarda seu próprio estado, como usuários, perguntas, dashboards e configurações, em um banco de aplicação. Hoje ele é um banco PostgreSQL separado, com usuário próprio, no mesmo servidor dos dados analíticos.

Usar para ele uma **instância PostgreSQL gerenciada separada, `db.t4g.micro`**. Motivo: desacoplamento. O estado da ferramenta de visualização fica independente do servidor de dados, o que facilita a vida se a ferramenta for migrada para outra, ou até para o Metabase Cloud, mais adiante.

| | `db.t4g.micro` separada (escolhida) | Mesmo servidor do banco refined |
|---|---|---|
| Desacoplamento dos dados | Independente: suas próprias falhas e atualizações | Compartilha o servidor, suas falhas e suas atualizações |
| Migrar a ferramenta de visualização depois, para outra ou para o Metabase Cloud | O estado está em sua própria instância, que pode ser mantida, movida ou removida sem tocar o servidor de dados | O estado está dentro do servidor de dados, e precisa ser extraído dele |
| Restaurar o banco refined | O estado do Metabase não é afetado | Uma restauração para um ponto anterior também desfaz os dashboards e configurações |
| Segurança | O usuário administrativo do Metabase fica em sua própria instância | Um usuário com todos os direitos sobre um banco no servidor de dados |
| Custo | Cerca de US$ 14 por mês, estimado | Nenhum além de seu armazenamento |
| Operação | Uma segunda instância gerenciada | Um servidor |

### Comparação entre o Metabase no ECS Fargate e o Amazon Quick Sight

| | Metabase no ECS Fargate | Amazon Quick Sight |
|---|---|---|
| Serviço gerenciado | Não: nós o operamos | Sim |
| Experiência para usuários de negócio | A ferramenta em uso hoje, com seu dashboard, filtros e mapa | Os readers exploram dashboards com detalhamento e filtros; os authors constroem suas próprias análises |
| Leitura do banco privado | O serviço executa dentro da VPC | Por uma conexão de VPC, disponível apenas na Enterprise Edition, com pelo menos duas sub-redes em zonas diferentes |
| Mapa ao vivo de cerca de 11.200 veículos | Funciona hoje com 11.197 veículos | A documentação da AWS não informa limite de pontos de um mapa; precisa ser testado |
| Atualização a cada minuto | Definida uma vez no dashboard, como é hoje | Com direct query, os dados são atualizados quando um dashboard é aberto. Uma atualização por tempo de um dashboard aberto não está documentada, e a AWS informa que o preço por capacidade é exigido para a atualização programática de dashboards. O FAQ de preços do Quick diz que as licenças de Reader atualizadas não incluem o preço por capacidade de Reader, e não diz se uma conta com elas ainda pode comprá-lo |
| Reescrita | Nenhuma | Datasets, cards, filtros e o mapa |
| Trabalho de operação | Um serviço ECS, um load balancer com certificado, login, atualizações e o backup de seu banco de aplicação | Nenhum |
| Banco de aplicação | Uma instância PostgreSQL gerenciada separada para seu estado | Nenhum para administrar |
| Modelo de preço | Fixo, seja qual for o número de usuários | Por usuário: US$ 24 por author e US$ 3 por reader; preço por capacidade para uma atualização ao vivo, a partir de US$ 250 por mês; uma possível taxa de conta (ver o aviso) |
| Principal risco | O trabalho de operação | A taxa de conta após a isenção, o preço por capacidade para o mapa ao vivo e a ausência de atualização por tempo documentada |

> **Aviso importante:** O Quick Sight pode cobrar uma taxa de conta de US$ 250 por mês, e até uma prova de conceito pode incorrer nela. Na página de preços do Quick Sight, ela se aplica se a conta tiver um usuário Pro, Q&A via topics ou Dashboard Q&A habilitado. A página de planos do Quick cobra a taxa das contas Essentials, Professional e Enterprise, e diz que as licenças de Reader por usuário são atualizadas para o Quick Essentials nas regiões onde o Quick está disponível; a `us-east-1` consta como suportada. Uma publicação de 26 de outubro de 2026 na AWS Quick Community, da conta `awsquick`, diz que, para contas com apenas usuários Author e Reader, a taxa é dispensada até 31 de março de 2027, o que implica que ela pode se aplicar depois. A publicação não é documentação, e a AWS não informa o que acontece após a isenção. Isso precisa ser confirmado com a AWS antes de criar qualquer conta. O teste gratuito de 30 dias do Enterprise dispensa a taxa.

### Outros candidatos considerados e descartados

- **Amazon Managed Grafana:** descartado devido a um possível problema relacionado à experiência de usuário para usuários de negócio.
- **Power BI service:** a atualização mínima de um workspace regular é de 30 minutos, o que não serve a um mapa ao vivo.
- **Power BI Desktop:** as cópias do arquivo do relatório não podem ser controladas, e cada usuário precisaria de acesso ao banco.
- **Metabase Cloud:** o custo foi considerado alto demais.

## Consequências

**Positivo:**
- O dashboard, os filtros, os scripts e o mapa ao vivo são aproveitados sem mudança.
- Os usuários mantêm a ferramenta que conhecem.
- O custo é fixo, sem cobrança por usuário e sem preço por capacidade.
- O estado do Metabase fica desacoplado do servidor de dados, o que facilita uma migração posterior da ferramenta de visualização.

**Negativo / Tradeoffs:**
- Uma segunda instância gerenciada para o banco de aplicação, cerca de US$ 14 por mês.
- Quebra a preferência por serviços gerenciados: nós operamos o serviço, o load balancer com seu certificado, o login, as atualizações e o backup de seu banco de aplicação.
- Os scripts de provisionamento rodam em Docker hoje, e precisam ser adaptados ao novo ambiente.
- A atualização do dashboard é uma configuração feita uma vez em sua interface, não provisionada como código.

### Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Tamanho da task | 1 vCPU e 2 GB, ligada 744 horas por mês | Assumido; a necessidade real do Metabase não foi medida |
| Preço do Fargate Linux/x86 | US$ 0,000011244 por vCPU-segundo e US$ 0,000001235 por GB-segundo | Página de preços do AWS Fargate, exemplo para US East (N. Virginia) |
| Preço do load balancer | US$ 0,0225 por hora e US$ 0,008 por LCU-hora | Página de preços do load balancer da AWS, exemplos para US East (N. Virginia) |
| Unidades de capacidade do load balancer | 1 LCU, o mês todo | Assumido; não medido |
| Instância do banco de aplicação | `db.t4g.micro`, 744 horas por mês, com 20 GB de armazenamento | Assumido; não medido |
| Preços do banco de aplicação | US$ 0,016 por hora e US$ 0,115 por GB-mês | Assumido; a confirmar nas páginas oficiais da AWS |
| Transferência de dados, logs e certificado | não incluídos | Não estimados |
| Authors e readers do Quick Sight | 1 author e 4 readers | Assumido; não definido |
| Preços do Quick Sight | US$ 24 por author, US$ 3 por reader, US$ 250 por 500 sessões e US$ 0,50 por cada sessão adicional | Páginas de preços da AWS; a região é um seletor que não foi lido, então a confirmar para `us-east-1` |
| Sessões de dashboard com atualização ao vivo | 1 tela aberta 8 horas por dia, ou o dia todo | Assumido; uma sessão é um período de 30 minutos |

### Cálculo do custo do Metabase no ECS Fargate

Mês de 744 horas.

- vCPU da task: 1 x 744 h x US$ 0,04048 = US$ 30,12
- Memória da task: 2 GB x 744 h x US$ 0,004446 = US$ 6,62
- Load balancer, por hora: 744 h x US$ 0,0225 = US$ 16,74
- Capacidade do load balancer: 1 LCU x 744 h x US$ 0,008 = US$ 5,95
- **Total: cerca de US$ 59,4 por mês**

### Cálculo do custo do banco de aplicação

- Instância: 744 h x US$ 0,016 = US$ 11,90
- Armazenamento: 20 GB x US$ 0,115 = US$ 2,30
- **Total: cerca de US$ 14,20 por mês**

Metabase com seu banco de aplicação: cerca de **US$ 73,6 por mês**.

### Cálculo do custo do Quick Sight

| Caso (US$ por mês) | Cálculo | Total |
|---|---|---|
| 1 author e 4 readers, sem atualização ao vivo | 24 + 4 x 3 | **36** |
| 1 author com preço por capacidade, 1 tela aberta 8 horas por dia | 24 + 250, pois 16 sessões por dia x 30 dias = 480 sessões | **274** |
| 1 author com preço por capacidade, 1 tela aberta o dia todo | 24 + 250 + 940 x 0,50, pois 48 x 30 = 1.440 sessões | **744** |

Os readers são cobrados por sessão no preço por capacidade, não por usuário. A taxa de conta de US$ 250 não está incluída, e seria acrescentada se se aplicar.

## Pontos em aberto

- Número de usuários, e se algum deles é o público.
- Como os usuários entram no Metabase.
- Tamanho da task, a ser medido com o dashboard real.
- O tamanho do banco de aplicação, e seu backup e sua restauração.
- O domínio e o certificado do load balancer.
- Como os scripts de provisionamento são adaptados, e como a atualização do dashboard é configurada.
- A política de atualização do Metabase.
- Confirmar a taxa do Quick Sight com a AWS, se o Quick Sight for reconsiderado.

## Referências

- [Preços do AWS Fargate](https://aws.amazon.com/fargate/pricing/)
- [Preços do Elastic Load Balancing (AWS)](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Preços do Quick Sight (AWS)](https://aws.amazon.com/quick/quicksight/pricing/)
- [Preços do Quick (AWS)](https://aws.amazon.com/quick/pricing/)
- [FAQ do Quick Sight (AWS)](https://aws.amazon.com/quick/quicksight/faqs/)
- [Conectando o Quick Sight a uma VPC (AWS)](https://docs.aws.amazon.com/quick/latest/userguide/working-with-aws-vpc.html)
- [Regiões da AWS para o Quick (AWS)](https://docs.aws.amazon.com/quick/latest/userguide/regions.html)
- [O Amazon Quick apresenta o Quick Essentials (AWS)](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-quick-essentials/)
- [Every Reader Gets Professional Capabilities (AWS Quick Community, 26 de outubro de 2026)](https://community.amazonquick.com/t/every-reader-gets-professional-capabilities/53958)
- [Atualização automática de página no Power BI (Microsoft)](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh)
