# ADR-009: Observabilidade

**Data:** 2026-12-09  
**Status:** Proposto

> **Em elaboração:** as decisões abaixo são propostas com seus tradeoffs, a serem discutidas uma por vez. Os pontos ainda não discutidos estão nos pontos em aberto. Duas opções foram comparadas para alarmes, dashboards e entrega de alertas: a **opção A, a solução CloudWatch**, e a **opção B, a solução Managed Grafana**. A opção A foi escolhida.

## Contexto

Hoje a observabilidade é uma pilha de **Grafana, Loki, Promtail e Alertmanager**, com o ruler do Loki avaliando as regras de alerta. Ela é baseada em logs estruturados, e funciona assim:

| Camada | O que existe hoje |
|---|---|
| Contrato de log | Uma linha JSON por evento no stdout: `timestamp`, `level`, `service`, `component`, `event`, `message`, e opcionalmente `execution_id`, `correlation_id` (a data lógica dos dados), `status`, `error_type`, `error_message` e um objeto `metadata`. Cerca de 230 nomes de evento distintos em 7 componentes. Uma ponte transforma os logs de bibliotecas de terceiros no mesmo formato |
| Ciclo de vida | Cada pipeline emite `execution_started`, depois `execution_finished` ou `execution_aborted`, um evento `execution_phase_metrics` com a duração de cada fase, e `quality_report_metrics` com os números de domínio (taxa de aceitação, taxa de perda, atraso de frescor, lacunas, drift) |
| Coleta | O Promtail lê os logs do Docker e os arquivos de log das tasks do Airflow. Apenas 3 labels são indexados; o resto é interpretado no momento da consulta |
| Dashboards | 7 dashboards com 75 painéis, atualizados a cada 30 s nos pipelines contínuos. Todas as métricas são derivadas de campos de log no momento da consulta: 80 campos numéricos e 21 contagens de evento |
| Alertas | 16 regras avaliadas a cada minuto: 5 sobre eventos de falha, 6 sobre limites de métrica (incluindo uma razão), 4 sobre a ausência de um evento, e 1 sobre drift |
| Entrega | Alertmanager: alertas críticos imediatos e repetidos a cada 30 minutos; avisos agrupados e repetidos a cada 12 horas; notificações de resolução; assuntos como `[CRITICAL][service] nome`; por e-mail |
| Artefatos | Os relatórios de qualidade, com uma seção de lineage, são gravados no armazenamento de metadados, independentemente dos logs |

**Achados sobre a pilha de hoje**
- O alert service está depreciado e nenhum pipeline envia para ele, então suas regras de aviso cumulativo (avisos consecutivos, itens com falha em 24 horas) já deixaram de existir.
- As regras de alerta cobrem 5 dos 7 componentes: o `gtfs` e o `refinedsynctripdetails` têm dashboards e nenhum alerta.
- O serviço de ingestão não tem alerta para a ausência de execuções, embora uma captura perdida não possa ser recuperada.
- O Loki não tem retenção configurada.
- O alerta de falha do `transformlivedata` lista eventos que seu código não emite, e os que ele emite disparam apenas em resultados ruins, não em exceções.
- O status de qualidade de uma execução, `PASS`, `WARN` ou `FAIL`, é escrito no relatório e nos logs, e nada alerta sobre ele.
- O backlog de requisições aguardando processamento não é monitorado.

**Requisitos**
- Resiliência e simplicidade do projeto, que pesam mais do que manter todas as funcionalidades de hoje.
- Um serviço gerenciado.
- Uma reescrita mínima dos pipelines.
- Os dashboards operacionais são para os engenheiros e o pessoal de plantão da plataforma, que entram na conta da AWS.
- A nova arquitetura cria sinais que não existiam, como a idade da mensagem mais antiga de uma fila, a profundidade de uma dead-letter queue e execuções de workflow com falha, e eles precisam ser monitorados.

## Decisão

### Logs

Manter o contrato de log, estendido apenas por dois campos opcionais para a nova arquitetura: o identificador da mensagem e sua contagem de recebimentos. Todo componente grava suas linhas JSON no stdout, e o **Amazon CloudWatch Logs** as coleta.

Tradeoffs:
- O serviço deixa de escolher seus próprios labels: a unidade de seleção passa a ser o log group de cada componente.
- O formato dos logs de cada serviço de computação precisa ser verificado, para que as linhas JSON sejam mantidas como emitidas e não encapsuladas.

Esta decisão é comum às duas opções. O custo dos logs é calculado em sua própria seção, também comum.

## Opção A: solução CloudWatch

### Sinais para os alarmes

Obter as métricas dos alarmes a partir do **formato de métricas embutidas**: a linha de log carrega a declaração da métrica, e o CloudWatch cria a métrica quando a linha chega. Somente os números de que os alarmes precisam são publicados, cerca de 20 para as 16 regras.

Requisitos:
- Os pipelines publicam seus números por nome, valor e uma unidade neutra, e nunca conhecem o formato que a plataforma usa para transformá-los em métricas. Somente o logger conhece esse formato, de modo que uma mudança de plataforma muda o logger e não os pipelines.
- Os números são declarados em um mapeamento, mantido fora do código do logger, que lista para cada evento o caminho do valor, o nome da métrica, sua unidade e, quando a métrica deve alarmar, o alarme com seu limite e sua severidade.

Condição: esta decisão só vale se as métricas puderem ser produzidas sem alterar as chamadas de log existentes. A forma recomendada é um adaptador no logger que lê o mapeamento. Se isso não puder ser feito, o custo da migração muda, e a decisão precisa ser revista.

Tradeoffs:
- Os alarmes leem métricas em vez de varrer os logs.
- Um teste pode verificar cada caminho do mapeamento contra um evento real, de modo que um campo renomeado é detectado antes da entrega.
- O logger é um módulo compartilhado, então sua mudança alcança todos os pipelines.
- Alguns números, como a taxa de aceitação, não estão nos eventos hoje e precisam ser adicionados.
- Uma métrica só é publicada quando seu evento é registrado, então as regras de ausência continuam dependendo de como o alarme trata dados ausentes.
- Mudar para outra plataforma substitui o adaptador e deixa os pipelines como estão.

### Fontes dos alarmes

Nenhum componente orquestra os pipelines, então nada sabe por si só se uma execução aconteceu. Os alarmes tomam, portanto, seus sinais de duas fontes:
- **A falha e o silêncio de um componente** são detectados a partir dos sinais que a AWS publica sobre ele, como os erros de uma função, execuções de workflow com falha, a idade da mensagem mais antiga de uma fila, a profundidade de uma dead-letter queue e a ausência de invocações. Eles não dependem de o código relatar a própria falha.
- **A qualidade dos dados** é detectada a partir dos números que os pipelines publicam, porque somente o pipeline conhece suas taxas de aceitação e de perda. Um relatório de qualidade que termina como `FAIL` gera um alerta imediato, e um `WARN` que se repete gera um alerta de degradação sustentada.

Um componente que trata a própria falha e informa sucesso à plataforma também publica um evento para essa falha, porque a plataforma não consegue vê-la.

Um snapshot pode ser salvo e nunca processado sem que nenhum componente falhe ou fique em silêncio, e nenhum orquestrador registra que a sua execução está faltando. Para lidar com essa limitação, **anomalias de processamento** serão sinalizadas por um alarme quando, em um período, os snapshots processados ficarem abaixo dos snapshots salvos por mais do que uma tolerância para o atraso do processamento. O alarme não estabelece que um snapshot foi perdido, portanto uma pessoa precisa verificar. Ele não acrescenta nenhum componente.

### Lembretes

Um alarme que continua em disparo é notificado novamente a intervalos regulares, porque um pipeline que roda a cada minuto acumula trabalho enquanto estiver parado, e uma notificação perdida para a ingestão significa posições que não podem ser recuperadas. O CloudWatch notifica apenas quando um alarme muda de estado, então uma pequena função agendada envia, a cada intervalo, **uma notificação-resumo** que lista todos os alarmes ainda em disparo, para o mesmo tópico dos alertas originais. Um resumo, e não uma mensagem por alarme, evita que uma única falha que dispara vários alarmes produza vários e-mails. O intervalo é um ponto em aberto.

### Monitoramento do alerta

A função de lembretes publica uma métrica de batimento cada vez que roda, e um alarme dispara quando o batimento está ausente por mais tempo que o esperado. Esse alarme é um alarme nativo, então não depende da função que ele vigia. O mesmo tratamento de dados ausentes é o que detecta o silêncio de um componente que deixa de escrever métricas.

### Governança dos alarmes

Cada pipeline tem um mapeamento de suas métricas, mantida como configuração, e toda métrica que deve alarmar o diz nela. Três consumidores leem o mesmo mapeamento: o logger, para publicar as métricas; o provisionamento da infraestrutura, para criar os alarmes; e uma automação, para verificar que os alarmes existem. A automação compara as métricas declaradas para alarmar, e os componentes que existem, com os alarmes que existem, e reporta cada lacuna: um alarme declarado que está ausente, um alarme que vigia uma métrica que não está declarada, e um componente sem seus alarmes de falha e de silêncio. O mapeamento é, portanto, o único lugar onde se pode ler quais métricas existem e quais delas alarmam.

### Dashboards

Fornecer os dashboards como **dashboards do CloudWatch sobre consultas do Logs Insights**, provisionados pelo Terraform, sem uma métrica customizada por painel.

Tradeoffs:
- Nenhum serviço, licença ou login a mais.
- Menos flexível que os painéis do Grafana, e com opções de atualização mais grossas.
- As consultas precisam ser reescritas, da LogQL para a linguagem do Logs Insights.

### Entrega dos alertas

Enviar os alarmes para **tópicos de notificação por severidade**, com assinaturas de e-mail. A mudança de estado de um alarme substitui a notificação de resolução.

Tradeoffs:
- A repetição da notificação não é nativa dos alarmes, e é fornecida por uma função agendada que envia um resumo dos alarmes ainda em disparo.
- O agrupamento e a deduplicação do Alertmanager são substituídos apenas em parte, por alarmes compostos.
- O assunto `[CRITICAL][service] nome` é mantido apenas em parte, pelo nome do alarme.

### Novos alarmes

Acrescentar os alarmes que decorrem da nova arquitetura: ausência de execuções do serviço de ingestão, idade da mensagem mais antiga nas filas, profundidade das dead-letter queues, execuções de workflow com falha e processamento atrasado em relação aos snapshots salvos. Os limites são pontos em aberto.

### O que permanece

Os relatórios de qualidade e o lineage permanecem no armazenamento de metadados como estão.

### Mapeamento de funcionalidades

| Funcionalidade de hoje | Substituição | Lacuna |
|---|---|---|
| Regras de falha e de limite | Métricas do formato de métricas embutidas, e alarmes | Nenhuma |
| Regra de razão, a taxa de aceitação | A taxa de aceitação é publicada como uma métrica | Nenhuma |
| Regras de ausência | Alarme que trata dados ausentes como violação | A verificar |
| Repetição das notificações | Uma função agendada envia um resumo dos alarmes ainda em disparo | Não nativa, fornecida por uma função |
| Agrupamento e deduplicação | Alarmes compostos | Parcial |
| Assunto com severidade e serviço | Nome do alarme | Parcial |
| Atualização de 30 s | Opções de atualização dos dashboards | Menor, a verificar |
| Painéis de fluxo de logs e falhas recentes | Widgets de tabela do Logs Insights | Nenhuma |
| Rastreio por `execution_id` entre pipelines | Logs Insights sobre vários log groups | Nenhuma |
| Coleta de logs do Docker e do Airflow | Não necessária | Os componentes deixam de existir |

### Consequências da opção A

**Positivo:**
- Os pipelines mantêm suas chamadas de log, e o logger ganha um adaptador que publica as métricas.
- Os alarmes e os dashboards são código, versionado no Terraform.
- Nada para operar: sem Loki, sem Promtail, sem Alertmanager.
- A cobertura de alertas cresce, pois os novos alarmes cobrem as lacunas encontradas na pilha de hoje.

**Negativo / Tradeoffs:**
- A repetição não é nativa, então uma função é construída, e o agrupamento e o assunto são parciais na entrega dos alertas.
- Os 75 painéis e as 16 regras precisam ser reescritos.
- Os dashboards são menos flexíveis que os do Grafana.

### Custo da opção A

Mês de 30 dias. As franquias gratuitas são compartilhadas e não são descontadas. Preços a confirmar nas páginas de preços da AWS.

| Item | Cálculo | US$ por mês |
|---|---|---|
| Métricas customizadas do formato de métricas embutidas | 20 x US$ 0,30 | 6,00 |
| Alarmes | 30 x US$ 0,10 | 3,00 |
| Dashboards | 7 x US$ 3,00 | 21,00 |
| Consultas do Logs Insights dos dashboards | 7 dashboards x 8 consultas x 1,6 MB x 60 atualizações por hora x 1 hora por dia x 30 dias = 161 GB x US$ 0,005 | 0,81 |
| Notificações por e-mail | Dentro da franquia gratuita | 0,00 |
| **Total da opção A** | | **30,81** |

Com os logs, comuns às duas opções, o total é de **US$ 31,91 por mês**.

A função de lembretes, seu agendamento e o alarme de batimento não estão na estimativa.

## Opção B: solução Managed Grafana

Fornecer os dashboards e os alertas com o **Amazon Managed Grafana**, sobre os mesmos logs do CloudWatch Logs da decisão de Logs. Nada muda nos pipelines nem no contrato de log.

### Dashboards

Fornecer os dashboards no Grafana, com a fonte de dados do CloudWatch, para as consultas do Logs Insights e as métricas. Os tipos de painel dos dashboards de hoje, séries temporais, stat e logs, existem no Grafana, então os 75 painéis mantêm seu layout, suas unidades e a atualização de 30 s. Apenas as consultas são reescritas, da LogQL para a linguagem do Logs Insights.

Tradeoffs:
- Um workspace para configurar, uma licença por usuário e um método de login.
- As consultas precisam ser reescritas.

### Alertas

Fornecer as regras de alerta no Grafana, avaliadas a cada minuto **diretamente sobre consultas do Logs Insights**, sem metric filters. A AWS documenta que consultas do CloudWatch Logs que retornam dados numéricos, por exemplo com o comando stats, suportam alertas. As notification policies encaminham os alertas por severidade para contact points do tipo Amazon SNS, que a AWS documenta, com assinaturas de e-mail. O e-mail não consta como um tipo de contact point, então passa pelas assinaturas do SNS. As políticas oferecem roteamento aninhado, configurações de agrupamento (group wait, de 30 segundos por padrão, e group interval, de 5 minutos por padrão) e um intervalo de repetição, de 4 horas por padrão. A AWS documenta esses padrões apenas nas páginas da versão 12 do Grafana, então o workspace precisa usar essa versão.

Tradeoffs:
- Cada avaliação executa uma consulta sobre os logs, então tem um custo de varredura e depende do serviço de consulta.
- As regras de alerta suportam apenas intervalos de tempo relativos fixos, segundo a AWS.
- Um workspace permite 100 regras de alerta, segundo a AWS, e a cota não pode ser ajustada. A AWS não diz se ela conta as regras ou suas instâncias, então as 20 regras e as novas podem ou não caber.
- As regras de ausência usam a configuração de ausência de dados da regra, que a AWS documenta com as opções No Data, Alerting e OK. Que um estado de ausência de dados envia uma notificação está implícito na documentação e não é afirmado.
- A AWS não informa o intervalo mínimo de avaliação de uma regra, nem as unidades do intervalo de repetição.

### Provisionamento como código

Provisionar os dashboards e as regras pela API do Grafana, a partir do Terraform com o provider do Grafana e um token de service account. A AWS documenta os tokens de service account, e um exemplo da AWS define o token para expirar após 2 horas, então o pipeline precisa criar tokens em tempo de execução.

Tradeoffs:
- Os dashboards e as regras não são recursos nativos da AWS no Terraform.
- O provisionamento de hoje a partir de arquivos montados não existe.

### Novos alarmes

Os mesmos novos alarmes da opção A, como regras de alerta do Grafana sobre as métricas nativas das filas e dos workflows, que a fonte de dados do CloudWatch lê.

### O que permanece

Os relatórios de qualidade e o lineage permanecem no armazenamento de metadados como estão.

### Mapeamento de funcionalidades

| Funcionalidade de hoje | Substituição | Lacuna |
|---|---|---|
| Regras de falha e de limite | Regras de alerta sobre consultas do Logs Insights | Nenhuma |
| Regra de razão, a taxa de aceitação | Expressão Math sobre duas consultas | Nenhuma |
| Regras de ausência | Regra com o estado de ausência de dados definido como Alerting | Nenhuma; que ela notifica está implícito na documentação |
| Repetição das notificações | Intervalo de repetição da notification policy, 4 horas por padrão, na versão 12 | Nenhuma; as unidades do intervalo não são informadas |
| Agrupamento e deduplicação | Agrupamento das notification policies, na versão 12 | Nenhuma |
| Assunto com severidade e serviço | Os templates de notificação alteram o título, a mensagem e o formato | Não documentado para o contact point do tipo SNS; a testar |
| Notificações de resolução | Mensagens de resolução dos contact points, que podem ser desativadas | Nenhuma, documentado para a versão 12 |
| Atualização de 30 s | Atualização do dashboard | Nenhuma |
| Painéis de fluxo de logs e falhas recentes | Painéis de logs com o Logs Insights | Nenhuma |
| Rastreio por `execution_id` entre pipelines | Logs Insights sobre vários log groups | Nenhuma |
| Coleta de logs do Docker e do Airflow | Não necessária | Os componentes deixam de existir |

### Motivos pelos quais o Managed Grafana poderia ser melhor

- **Ele fecha as lacunas da entrega de alertas da opção A:** intervalo de repetição, agrupamento e roteamento aninhado por severidade são o que o Alertmanager faz hoje, e a AWS os documenta para as notification policies da versão 12.
- **Ele remove as métricas e o adaptador:** as regras consultam os logs diretamente, então não há métricas customizadas nem mudança no logger. Os caminhos dos campos continuam sendo um contrato.
- **Ele mantém a apresentação dos dashboards:** é a ferramenta de hoje, então os 75 painéis não são redesenhados, apenas suas consultas são reescritas, com painéis mais ricos e atualização de 30 s.
- **Um só lugar para dashboards e alertas:** a mesma ferramenta mostra os logs e as métricas dos outros serviços, pela fonte de dados do CloudWatch.
- **Um custo menor na estimativa:** as licenças de poucos operadores custam menos que os dashboards além dos gratuitos.

### Motivos pelos quais ele poderia ser pior

- **Uma licença e um login por usuário**, e um workspace para configurar e manter.
- **A avaliação dos alertas depende do workspace e do serviço de consulta**, enquanto os alarmes do CloudWatch são nativos das métricas.
- **Terraform por meio de um token de curta duração**, e não com recursos nativos da AWS.
- **Limites:** intervalos de tempo relativos fixos nas regras e 100 regras por workspace.
- **A documentação dos padrões de alerta é apenas da versão 12**, então o workspace precisa usar essa versão, e o assunto da notificação do SNS e o intervalo de avaliação não são documentados.

### Consequências da opção B

**Positivo:**
- Os pipelines e o contrato de log não mudam.
- A entrega dos alertas mantém a repetição, o agrupamento e o roteamento de hoje.
- Os painéis dos dashboards são reaproveitados, com novas consultas.
- Nada para operar: sem Loki, sem Promtail, sem Alertmanager.

**Negativo / Tradeoffs:**
- Uma licença por usuário, um workspace e um login para configurar.
- Os 75 painéis e as 16 regras precisam de novas consultas.
- O provisionamento como código passa por uma API e um token.

### Custo da opção B

Mês de 30 dias. Preços a confirmar nas páginas de preços da AWS.

| Item | Cálculo | US$ por mês |
|---|---|---|
| Licenças, 1 editor | 1 x US$ 9 | 9,00 |
| Licenças, 1 editor e 2 viewers | 9 + 2 x US$ 5 | 19,00 |
| Consultas do Logs Insights dos dashboards | 7 dashboards x 8 consultas x 1,6 MB x 120 atualizações por hora x 1 hora por dia x 30 dias = 323 GB x US$ 0,005 | 1,61 |
| Consultas do Logs Insights das regras de alerta | 30 regras x 43.200 avaliações x 0,4 MB = 518 GB x US$ 0,005 | 2,59 |
| Notificações por e-mail | Dentro da franquia gratuita | 0,00 |
| **Total da opção B** | 1 editor, ou 1 editor e 2 viewers | **13,20 ou 23,20** |

Com os logs, comuns às duas opções, o total é de **US$ 14,30 ou US$ 24,30 por mês**.

## Comparação das opções

| | Opção A: solução CloudWatch | Opção B: solução Managed Grafana |
|---|---|---|
| Camadas entre os logs e o alerta | Métricas publicadas pelo logger, e alarmes | A regra consulta os logs diretamente |
| Métricas customizadas | Cerca de 20 | Nenhuma |
| Mudança no código | Um adaptador no logger compartilhado e alguns números acrescentados aos eventos | Nenhuma |
| Repetição das notificações | Uma função agendada que envia um resumo | Intervalo de repetição das políticas, 4 horas por padrão, na versão 12 |
| Agrupamento e deduplicação | Parcial, com alarmes compostos | Agrupamento das políticas, na versão 12 |
| Assunto da notificação | Parcial, pelo nome do alarme | Templates; não documentado para o contact point do SNS |
| Silenciar durante manutenção | Mute rules de alarmes: únicas ou recorrentes, até 100 alarmes por regra; os alarmes continuam sendo avaliados, e as ações silenciadas são disparadas de novo ao final se o alarme ainda estiver em disparo | Silences por label e mute timings nas notification policies |
| Ver o que está em disparo agora | A lista de alarmes filtrada por estado | A visão das regras de alerta e de suas instâncias |
| Regras em um só lugar | Um alarme para cada métrica, declarado com ela na declaração das métricas | Uma regra que consulta os logs |
| Dashboards | Menos flexíveis, atualização mais grossa | Painéis mais ricos, atualização de 30 s |
| Retrabalho dos dashboards | Redesenhados como widgets, com novas consultas | Mesmos tipos de painel, novas consultas |
| Como código | Recursos nativos do Terraform | Terraform com o provider do Grafana e um token de curta duração |
| Login dos visualizadores | Credenciais da AWS com permissões do CloudWatch | IAM Identity Center ou um provedor SAML, no workspace |
| O que um visualizador alcança | O que as permissões da AWS permitem, então a política precisa ser mantida restrita; limitá-la a um dashboard não foi verificado | Somente o workspace, com os papéis Admin, Editor e Viewer e permissões por dashboard e por pasta |
| Custo por visualizador | Nenhum | Uma licença por usuário |
| Compartilhamento fora da equipe | Até cinco pessoas por e-mail para cada dashboard, single sign-on para todos os dashboards, ou um link público | Snapshots públicos com as consultas removidas; acesso anônimo não confirmado |
| Domínio de falha dos alertas | Alarmes nativos sobre métricas | Avaliação no workspace, sobre o serviço de consulta |
| Limites | Não verificados | 100 regras por workspace e intervalos de tempo relativos fixos |
| Custo sem os logs, na estimativa | US$ 30,81 por mês | US$ 13,20 ou US$ 23,20 por mês |
| Custo com os logs, na estimativa | US$ 31,91 por mês | US$ 14,30 ou US$ 24,30 por mês |
| O que precisa ser verificado | Dados ausentes como violação, opções de atualização | O assunto da notificação do SNS, o intervalo de avaliação, o significado da cota de 100 |

Como a comparação se lê:
- A opção A é a mais nativa: tudo é um recurso da AWS com permissões da AWS, e nada é acrescentado para operar, mas ela não tem repetição nativa e tem apenas parte do agrupamento e do assunto dos alertas, e seus dashboards custam por dashboard. Desde fevereiro de 2026 ela tem mute rules de alarmes, que lhe dão um equivalente do silenciamento da opção B.
- No acesso, a opção A é a mais forte para o público dos dashboards operacionais, que já entra na conta da AWS: a opção B acrescentaria uma licença por pessoa, um método de login e a atribuição de papéis, sem benefício para esse público.
- A opção B mantém a entrega de alertas de hoje e a aparência dos dashboards, e custa menos na estimativa, mas acrescenta um workspace, uma licença por usuário, um login e um token para o provisionamento, e suas regras de alerta dependem de uma consulta a cada avaliação.
- A estimativa dos dashboards, nas duas opções, se apoia em premissas ainda não medidas, e as franquias gratuitas do CloudWatch não são descontadas.

## Decisão entre as opções

A opção A, a solução CloudWatch, é a escolhida. Os critérios de maior peso são resiliência e simplicidade: o menor número de partes para operar, e alertas decididos pela própria AWS sem depender de um workspace nem de consultas aos logs.

O que se ganha:
- Nenhum serviço extra para operar: nenhum workspace, licença, método de login ou token, somente uma pequena função agendada.
- Os alertas são alarmes sobre métricas avaliados pela AWS, independentes de um workspace.
- O público já entra na conta da AWS.
- Os alarmes e os dashboards são recursos nativos do Terraform.
- Os alarmes leem métricas e não varrem os logs.

O que se perde, em comparação com a opção B:
- O agrupamento das notificações é parcial, com alarmes compostos.
- O assunto da notificação é parcial, pelo nome do alarme.
- Os painéis dos dashboards são menos flexíveis, e as opções de atualização estão a verificar.
- A repetição das notificações não é nativa, então uma pequena função agendada precisa ser construída.
- O custo mensal é maior na estimativa.
- O logger compartilhado muda, com um adaptador e um mapeamento das métricas.

## Alternativas consideradas e descartadas

- **Loki, Promtail e Grafana operados por nós:** contra a preferência por serviços gerenciados, e os logs dos serviços de computação gerenciados não podem ser coletados do Docker.

## Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Volume de log por execução, `transformlivedata` | cerca de 27 KB | Logs locais, 25 execuções |
| Volume de log por execução, `refinedtripfacts` | cerca de 8,4 KB | Logs locais, apenas 3 execuções |
| Volume de log por execução, `updatelatestpositions` | cerca de 6,5 KB de eventos JSON | Logs locais, apenas 3 execuções |
| Volume de log por execução, `gtfs` | cerca de 41 KB | Logs locais, 4 execuções |
| Execuções por mês dos pipelines contínuos | 44.640, uma por minuto | Assumido |
| Volume de log, ingestão e pipelines stateful | não repetido | Estimado em seus próprios ADRs |
| Métricas do formato de métricas embutidas, opção A | cerca de 20 | Contagem das 16 regras e dos novos alarmes |
| Alarmes, opção A | 30: cerca de 20 das regras, mais 10 novos | Contagem das regras; os novos são assumidos |
| Regras de alerta, opção B | 30, avaliadas a cada minuto | A mesma contagem dos alarmes |
| Dashboards | 7 | Contagem dos dashboards |
| Consultas de um dashboard | 8 | Assumido, a partir dos painéis de hoje |
| Dados varridos por uma consulta de um dashboard | 1,6 MB, uma hora do componente mais movimentado | Derivado dos 27 KB por execução |
| Uso de um dashboard | aberto 1 hora por dia | Assumido |
| Atualização de um dashboard | 1 minuto na opção A, 30 segundos na opção B | Assumido; as opções do CloudWatch estão a verificar |
| Dados varridos por uma avaliação de alerta | 0,4 MB | Assumido, para janelas de 5 a 60 minutos de um componente |
| Usuários do workspace do Grafana | 1 editor, ou 1 editor e 2 viewers | Assumido; não definido |
| Preços do CloudWatch | US$ 0,50 por GB ingerido, US$ 0,03 por GB-mês armazenado, US$ 0,30 por métrica, US$ 0,10 por alarme, US$ 3,00 por dashboard, US$ 0,005 por GB varrido | Assumido; a confirmar nas páginas de preços da AWS |
| Preços do Managed Grafana | US$ 9 por editor e US$ 5 por viewer | Página de preços da AWS; a região é um seletor que não foi lido, então a confirmar para `us-east-1` |
| Retenção dos logs | 3 meses | Assumido |

As franquias gratuitas são compartilhadas e não são descontadas.

### Custo dos logs, comum às duas opções

- Volume por mês: 44.640 x (27 KB + 8,4 KB + 6,5 KB) + 31 x 41 KB = 1,87 GB
- Ingestão: 1,87 GB x US$ 0,50 = US$ 0,94
- Armazenamento: 3 meses x 1,87 GB x US$ 0,03 = US$ 0,17
- **Total: US$ 1,10 por mês**, para os quatro componentes com volume medido.

Os custos de cada opção estão em suas próprias seções.

## Pontos em aberto

- O intervalo da notificação-resumo, e se ele difere por severidade: hoje os alertas críticos se repetem a cada 30 minutos e os avisos a cada 12 horas.
- Os limites dos novos alarmes.
- A observabilidade do ambiente de desenvolvimento local, que hoje roda em Docker.
- Como um alarme trata a ausência de dados, e como o assunto da notificação é construído. Ambos a verificar na documentação da AWS.
- O formato dos logs de cada serviço de computação, para que as linhas JSON não sejam encapsuladas.
- As opções de atualização dos dashboards.
- Quem recebe as notificações, e a retenção dos logs.
- Os dois campos opcionais acrescentados ao contrato, o identificador da mensagem e a contagem de recebimentos.
- Opção B: o uso da versão 12 do Grafana no workspace, as unidades do intervalo de repetição, o assunto da notificação do SNS, o intervalo de avaliação de um minuto e o significado da cota de 100 regras.
- Opção B: a regra de razão, pois a documentação mostra comparações com expressões Math e não uma divisão.
- Silenciar alertas, por exemplo durante manutenção, e ver os alertas em disparo no momento: o Alertmanager faz isso hoje, e as duas opções oferecem um equivalente, mostrado na comparação; os detalhes de cada uma estão a verificar.
- O histórico de mudanças das regras de alerta em cada opção, e por quanto tempo o CloudWatch guarda o histórico dos estados de um alarme: o único valor encontrado, 14 dias, vem de fontes mais antigas, e nada foi encontrado para o Grafana.
- Alertas que carregam uma explicação de seu impacto, como as regras de hoje: se isso é mantido em cada opção.
- As permissões somente de leitura do pessoal de plantão para os dashboards, para que vê-los não dê mais acesso do que o trabalho exige.
- Opção B: como os usuários entram no workspace, e quem é editor ou viewer.
- Opção B: a criação do token de service account no pipeline do Terraform.

## Referências

- [Especificação do formato de métricas embutidas do CloudWatch (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html)
- [CloudWatch Logs: logs suportados e campos descobertos (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_AnalyzeLogData-discoverable-fields.html)
- [Métricas do CloudWatch disponíveis para o Amazon SQS (AWS)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [Criando alarmes para dead-letter queues (AWS)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html)
- [Monitoramento do Step Functions com métricas do CloudWatch (AWS)](https://docs.aws.amazon.com/step-functions/latest/dg/procedure-cw-metrics.html)
- [Preços do Amazon Managed Grafana (AWS)](https://aws.amazon.com/grafana/pricing/)
- [Cotas do Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/AMG_quotas.html)
- [Contact points do Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-alerting-explore-contacts.html)
- [Notification policies do Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-notification-policies.html)
- [Editor de consultas do CloudWatch Logs no Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/CloudWatch-using-the-logs-query-editor.html)
- [Regras de alerta gerenciadas pelo Grafana no Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-alerting-configure-grafanamanaged.html)
- [Notificações e templates do Amazon Managed Grafana, versão 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-manage-notifications.html)
- [Contact points do Amazon Managed Grafana, versão 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-contactpoints.html)
- [Regras de alerta gerenciadas pelo Grafana, versão 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-grafanamanaged.html)
- [Service accounts no Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-service-accounts.html)
- [Provider do Grafana para o Terraform](https://registry.terraform.io/providers/grafana/grafana/latest/docs)
- [Mute rules de alarmes do Amazon CloudWatch (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-mute-rules.html)
- [Anúncio das mute rules de alarmes do Amazon CloudWatch (AWS)](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-cloudwatch-alarm-muting-rules)
- [Silences do Amazon Managed Grafana, versão 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-silences.html)
- [DescribeAlarmHistory do Amazon CloudWatch (AWS)](https://docs.aws.amazon.com/goto/WebAPI/monitoring/DescribeAlarmHistory)
- [Compartilhamento de dashboards do CloudWatch (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-dashboard-sharing.html)
- [Papéis de usuário do Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/Grafana-user-roles.html)
- [Autenticação SAML no Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/authentication-in-AMG-SAML.html)
- [Permissões de dashboards e pastas do Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/dashboard-and-folder-permissions.html)
- [Compartilhamento de um dashboard no Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/share-a-dashboard.html)
