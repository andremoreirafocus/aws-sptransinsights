# Registros de Decisão Arquitetural (ADRs)

Um ADR documenta uma decisão arquitetural significativa: o contexto que a motivou, o que foi decidido, as alternativas descartadas e as consequências (positivas e negativas) resultantes.

O objetivo não é justificar escolhas depois do fato, mas registrar o raciocínio no momento da decisão, para que colaboradores futuros entendam *por que* o código é como é — não apenas *o que* ele faz.

## Como usar

- Cada ADR é imutável após aceito. Se uma decisão for revisada, um novo ADR substitui o anterior (marcar o antigo como `Substituído por ADR-XXX`).
- Para propor uma nova decisão, crie um arquivo seguindo o padrão `NNN-titulo-em-kebab-case.md` com status `Proposto`, seguindo a estrutura dos ADRs existentes.
- Numere sequencialmente a partir do próximo número disponível.

---

## Índice de decisões

| ADR | Título | Status |
|-----|--------|--------|
| [ADR-001](./001-aws-como-plataforma-e-terraform.md) | AWS como plataforma e Terraform para infraestrutura como código | Proposto |
| [ADR-002](./002-ingestao-em-ecs-fargate-com-buffer-em-efs.md) | Serviço de ingestão em ECS Fargate com buffer em EFS | Proposto |
| [ADR-003](./003-coreografia-e-processamento-dos-pipelines-continuos-stateless.md) | Coreografia e processamento dos pipelines contínuos stateless | Proposto |
| [ADR-004](./004-pipeline-stateful-refinedfinishedtrips.md) | Pipeline stateful `refinedfinishedtrips` no ECS com SQS na entrada e na saída | Proposto |
| [ADR-005](./005-ingestao-e-processamento-do-gtfs.md) | Pipelines de ingestão e processamento do GTFS | Proposto |
| [ADR-006](./006-armazenamento-da-camada-trusted-para-as-posicoes-dos-onibus.md) | Armazenamento da camada trusted para as posições dos ônibus | Proposto |
| [ADR-007](./007-armazenamento-da-camada-refined.md) | Armazenamento da camada refined | Proposto |
| [ADR-008](./008-visualizacao.md) | Visualização | Proposto |
| [ADR-009](./009-observabilidade.md) | Observabilidade | Proposto |
| [ADR-010](./010-ambientes-e-implantacao.md) | Ambientes e implantação | Proposto |
