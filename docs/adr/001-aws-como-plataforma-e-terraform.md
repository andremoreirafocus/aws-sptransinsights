# ADR-001: AWS como plataforma e Terraform para infraestrutura como código

**Data:** 2026-12-07  
**Status:** Aceito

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

## Alternativas consideradas e descartadas

- **Permanecer auto-hospedado:** mantém todo o esforço de operação conosco.
- **Outro provedor de nuvem:** não houve avaliação detalhada; os ADRs legados já apontavam para a AWS.
- **CloudFormation:** específico da AWS e mais verboso.
- **AWS CDK:** acrescenta uma camada de programação para gerar CloudFormation.
- **Criação manual pelo console:** não é reproduzível nem revisável.
- **Região `sa-east-1`:** latência menor até a SPTrans, mas preços mais altos.

## Consequências

**Positivo:**
- Menos componentes para operar e atualizar.
- Ambientes reproduzíveis.

**Negativo / Tradeoffs:**
- Dependência de serviços específicos da AWS.
- Custo mensal recorrente.
- Latência até a API da SPTrans maior do que em `sa-east-1`.
- O estado do Terraform precisa ser armazenado e protegido.
