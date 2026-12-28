# ADR-010: Ambientes e implantação

**Data:** 2026-12-28  
**Status:** Proposto

## Contexto

Hoje todo o desenvolvimento acontece em `dags-dev/`, e um script promove um pipeline para `airflow/dags/` depois que ele passa por lint, varredura de segurança e testes ([ADR-0008 legado](../legacy/adr/0008-workflow-de-promocao-de-pipelines.md)). Os microsserviços são reimplantados por um script que os constrói e reinicia.

Na AWS não há `airflow/dags/`. A separação entre desenvolvimento e produção, e a forma como uma versão chega à produção, precisam ser providas de outra maneira.

Alguns recursos são cobrados por hora, como o banco de dados e o load balancer, então um segundo ambiente pode pagar por eles duas vezes.

## Decisão

### Contas separadas

Desenvolvimento e produção rodam em **contas AWS separadas**, ambas definidas pelo mesmo código Terraform.

- **Por que contas separadas:** um erro em desenvolvimento não alcança os dados nem as permissões de produção.
- **Por que o mesmo código:** o desenvolvimento não se distancia da produção.

### Custo do ambiente de desenvolvimento

Os recursos cobrados por hora rodam em desenvolvimento somente quando necessários.

| # | Componente | Em desenvolvimento |
|---|---|---|
| 1 | Banco de dados da camada refined | **Aurora Serverless v2**, com capacidade mínima zero, para que pause quando ocioso. Mesmo engine da produção ([ADR-007](./007-armazenamento-da-camada-refined.md)) |
| 2 | Serviço de dashboards e seu banco de dados de aplicação ([ADR-008](./008-visualizacao.md)) | Rodam somente quando necessários |
| 3 | Load balancer do serviço de dashboards | O mesmo da produção, criado com Terraform somente quando necessário. O certificado e a zona DNS são permanentes, então o endereço não muda |

**Condição:** o banco de dados da camada refined só pausa quando nada está conectado a ele, então a ingestão, os pipelines e o serviço de dashboards de desenvolvimento não rodam o tempo todo.

### Release

Uma versão é **construída uma única vez** e validada em desenvolvimento. O **Terraform** então implanta em produção essa mesma imagem, com a configuração e a infraestrutura que foram testadas com ela.

As duas contas usam um **ECR comum**, então a imagem que roda em produção é a que rodou em desenvolvimento, sem cópia e sem uma segunda construção. O que difere entre desenvolvimento e produção é a **versão da imagem** que cada um executa, e promover é apontar a produção para a versão validada em desenvolvimento.

As mudanças em tabelas do banco de dados e em dashboards fazem parte do release.

- **Por que construir uma única vez:** o que roda em produção é o que foi testado.
- **Por que juntos:** uma nova imagem pode esperar uma nova configuração ou um novo recurso, e atualizar apenas a imagem falharia em produção depois de funcionar em desenvolvimento.

### Pipeline de implantação

Um pipeline automatizado no **GitHub Actions** executa o release:

1. Lint, varredura de segurança e testes.
2. Construção da imagem.
3. Implantação em desenvolvimento com Terraform.
4. **Aprovação manual.**
5. Implantação em produção com Terraform.

Uma versão é validada, e pode ir para produção, somente quando passou por **todas as fases** do pipeline que vêm antes. Uma fase que falha interrompe o release.

O repositório é **público**, para que a aprovação manual nativa do GitHub Actions esteja disponível sem um plano Enterprise.

O pipeline acessa a AWS com credenciais de curta duração, sem chaves armazenadas.

- **Por que automatizado:** mantém o controle de qualidade de hoje.
- **Por que aprovação manual:** nada chega à produção sem a decisão de uma pessoa.
- **Por que GitHub Actions:** roda onde o código está e exige pouca configuração.

### Rollback

O rollback de um release é feito **apontando a produção de volta para o release anterior**: um job do pipeline aplica, com Terraform, a última versão boa, sem construí-la nem testá-la novamente, e com aprovação manual. A imagem, a configuração e a infraestrutura voltam juntas.

- **Por quê:** essa versão já passou por todas as fases, então construí-la de novo só acrescenta atraso enquanto a produção está falhando.

**Condições:**
- As imagens anteriores são mantidas no ECR comum.
- As mudanças no banco de dados são compatíveis com a versão anterior, porque voltar para uma imagem antiga não desfaz uma mudança em uma tabela.

## Alternativas consideradas e descartadas

- **Um repositório privado, com a implantação em produção iniciada manualmente:** qualquer pessoa com acesso de escrita poderia iniciá-la, sem uma etapa de aprovação.
- **Fazer rollback revertendo o código e executando o pipeline inteiro de novo:** leva uma execução completa enquanto a produção está falhando.
- **Sem rollback, apenas corrigindo para a frente:** a produção permanece quebrada enquanto a correção é escrita.
- **Uma única conta, com os ambientes separados por nomes:** a separação dependeria de todas as permissões serem escritas corretamente.
- **AWS CodePipeline com CodeBuild:** mantém as permissões e a aprovação dentro da AWS, mas é mais infraestrutura para definir e manter.
- **Um banco de dados provisionado em desenvolvimento:** cobrado enquanto ocioso.
- **Parar os recursos em um agendamento:** a AWS inicia novamente um cluster Aurora parado depois de sete dias, e um load balancer não pode ser parado.
- **Um túnel até o serviço de dashboards em vez de um load balancer em desenvolvimento:** o load balancer e suas regras não seriam testados antes da produção.

## Consequências

**Positivo:**
- Um erro em desenvolvimento não alcança a produção.
- Um release é reproduzível: a mesma imagem, configuração e infraestrutura.
- Os recursos cobrados por hora do desenvolvimento são pagos somente enquanto em uso.

**Negativo / Tradeoffs:**
- Uma segunda conta para configurar e manter.
- O dimensionamento e o desempenho do banco de dados não são testados em desenvolvimento.
- Alguém precisa remover os recursos criados sob demanda, ou eles continuam sendo cobrados.
- A implantação depende de um serviço fora da AWS, que detém permissão para implantar nas duas contas.
- O código, o pipeline e o histórico do repositório são visíveis a todos, então nenhum segredo pode estar em nenhum deles.

Nenhuma estimativa de custo foi feita.

## Pontos em aberto

Este ponto será tratado durante a implementação.

- Como as mudanças de banco de dados e de dashboards de um release são aplicadas.

## Referências

- [Managing environments for deployment (GitHub)](https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [Scaling to zero capacity with automatic pause and resume (Aurora)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
- [Stopping and starting an Aurora DB cluster (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-cluster-stop-start.html)
