# ADR-006: Armazenamento da camada trusted para as posições dos ônibus

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

Hoje a camada trusted das posições é formada por arquivos Parquet. Eles são gravados pelo `transformlivedata`, um arquivo por snapshot, particionados por ano, mês, dia e hora. Com a ingestão a cada minuto, cerca de 10.000 registros por minuto, ou cerca de 14 milhões por dia, são gravados como 1.440 arquivos por dia de cerca de 200 KiB cada. São cerca de 280 MiB por dia e cerca de 100 GiB por ano.

Como as posições são usadas:
- O `updatelatestpositions` lê o arquivo mais recente, logo depois de ele ser gravado.
- O `refinedfinishedtrips` lê as posições à medida que chegam, e uma janela das últimas horas quando inicia.
- Não se espera que alguém leia posições antigas.

Os dados são gravados uma vez, lidos logo depois pelos pipelines em tempo real, e não lidos de novo.

O particionamento por hora acelera as leituras de uma janela de horas, que o `refinedfinishedtrips` repete a cada execução hoje. O pipeline redesenhado lê cada novo arquivo à medida que chega, então essa aceleração deixa de ser necessária.

## Decisão

Manter as posições da camada trusted como **arquivos Parquet** no Amazon S3, um arquivo por snapshot, particionados por dia com a partição de hora descartada, e executar uma **compactação diária dos dias cujos arquivos têm todos mais de 2 dias** em um arquivo Parquet por dia. Sem formato de tabela e sem catálogo.

A compactação grava primeiro o arquivo compactado, verifica que ele contém o mesmo número de registros que os arquivos que substitui, e só então os exclui.

Motivos:

- **Por que compactar:** reduz cerca de 525.600 objetos por ano para cerca de 365, um por dia, cada um de cerca de 280 MiB, dentro do tamanho que a AWS recomenda para motores de consulta como o Athena, cerca de 128 MB. Menos objetos são mais baratos de listar e de mover para uma classe de armazenamento mais fria.
- **Por que apenas arquivos com mais de 2 dias:** os pipelines em tempo real leem os arquivos mais novos, e uma janela das últimas horas quando iniciam, então nenhum leitor toca arquivos com mais de 2 dias. A compactação nunca disputa com um leitor, e não precisa de uma substituição atômica.
- **Por que a partição de hora é descartada:** ela existia para acelerar as leituras de uma janela de horas, que o `refinedfinishedtrips` redesenhado não repete, pois lê cada novo arquivo à medida que chega. Com o mesmo layout para os arquivos ao vivo e compactados, nenhuma consulta depende de o dia já ter sido compactado.
- **Por que sem formato de tabela:** o benefício que ele acrescentaria aqui é uma compactação atômica, que não é necessária, pois nenhum leitor toca os arquivos que estão sendo compactados. Ele também colocaria um catálogo no caminho de escrita de cada execução, exigiria uma atualização do DuckDB, e exigiria a limpeza de 1.440 snapshots de tabela por dia.
- **Por que sem controle de concorrência:** os pipelines seguintes são disparados pelos anteriores, então um arquivo só é lido depois de sua gravação ter terminado, e a atualização de um único objeto do S3 é atômica, então nenhum leitor vê um arquivo incompleto. O workflow tem um único gravador por vez, então também não há gravações concorrentes. O isolamento que um formato de tabela oferece, portanto, não é necessário.
- **Por que um arquivo por snapshot:** enquanto um dia não é compactado, reprocessar um snapshot sobrescreve o mesmo objeto, e a AWS documenta que uma atualização de uma única chave é atômica. Uma execução repetida é segura, e nenhuma linha precisa ser substituída.

### Evolução do schema

O schema das posições é o contrato mantido em configuração: a suíte de expectativas que os dados gravados devem satisfazer, que lista as colunas e seus tipos. As mudanças seguem estas regras:

- **Apenas mudanças aditivas são feitas no próprio local.** Uma nova coluna é anulável e acrescentada ao final. Os leitores leem por nome de coluna, então os arquivos gravados antes da mudança retornam NULL para a nova coluna.
- **Mudanças que quebram compatibilidade não são feitas no próprio local.** Remover ou renomear uma coluna, ou mudar seu tipo, é feito reconstruindo os dias afetados a partir da camada raw.
- **Schemas mistos são esperados.** Arquivos gravados antes e depois de uma mudança coexistem, e a compactação os lê por nome e grava um arquivo com todas as colunas.

Por que apenas mudanças aditivas: sem um formato de tabela, nada nos arquivos registra uma mudança de schema, então as mudanças feitas no próprio local ficam limitadas às que mantêm os arquivos antigos legíveis.

### Evolução do particionamento

Uma mudança do layout de particionamento vale a partir de uma data, para os arquivos gravados daí em diante. Os dias já gravados mantêm seu layout até expirarem com a retenção, ou são reconstruídos a partir da camada raw se alguém precisar deles no novo layout. Não se espera que alguém leia posições antigas, então o custo de deixá-los como estão é baixo.

Por que a partir de uma data: sem um formato de tabela, mudar o particionamento não reescreve os dados existentes, então a mudança não pode ser retroativa sem uma reconstrução. A reconstrução é possível porque a camada raw é a fonte da verdade, e fazê-la sob demanda custa menos que reescrever tudo.

**Quando revisitar a escolha do Apache Iceberg:** se surgir mais de um gravador das posições, se as mudanças de schema que quebram compatibilidade se tornarem frequentes, ou se surgir um leitor de posições antigas.

## Alternativas consideradas e descartadas

- **Tabelas Apache Iceberg com uma compactação diária ordenada por veículo:** a compactação atômica que ele oferece não é necessária, pois nenhum leitor toca os arquivos que estão sendo compactados. Acrescenta um catálogo no caminho de escrita, uma atualização do DuckDB e a limpeza de snapshots de tabela.
- **Deixar os arquivos como foram gravados, sem compactação:** cerca de 525.600 objetos por ano para listar, mover para uma classe de armazenamento mais fria e eventualmente excluir, o que cresce com a retenção.
- **Compactação por um serviço gerenciado, como o otimizador do Glue Data Catalog, o `OPTIMIZE` do Athena ou o S3 Tables, ou por um job Spark próprio:** eles exigem um catálogo ou outro motor, para um trabalho que o motor existente, o DuckDB, pode fazer.
- **Particionar por veículo:** com milhares de veículos, multiplicaria os arquivos.

## Consequências

**Positivo:**
- Sem catálogo e sem formato de tabela: o caminho de escrita dos pipelines em tempo real não depende de um catálogo, e o DuckDB não precisa de atualização.
- O layout é o mesmo para os arquivos ao vivo e compactados, então nenhuma consulta depende de o dia já ter sido compactado.
- Mudanças aditivas de schema não quebram os leitores nem os arquivos já gravados.
- O número de objetos fica baixo: cerca de 365 por ano, mais os últimos dias ainda não compactados.

**Negativo / Tradeoffs:**
- Um job de compactação diário para agendar e monitorar.
- Reprocessar um snapshot de um dia que já foi compactado não pode sobrescrever seu arquivo, pois ele não existe mais. É preciso substituir o arquivo compactado daquele dia.
- **Limitação:** gravações concorrentes nos mesmos arquivos não são suportadas. O S3 não tem bloqueio para gravadores concorrentes, e o último a gravar prevalece. Um backfill e a compactação não devem trabalhar nos dados do mesmo dia ao mesmo tempo, e um formato de tabela teria fornecido esse controle.
- Os últimos 2 dias permanecem como 1.440 arquivos pequenos cada.
- O gravador particiona apenas por dia, e os leitores em tempo real encontram os arquivos pelo nome: o `updatelatestpositions` o mais recente, e o `refinedfinishedtrips` os arquivos de sua janela, em vez de usar a partição de hora. O efeito no tempo de leitura não foi medido.
- Após uma mudança de layout, os dias já gravados mantêm o layout anterior até expirarem ou serem reconstruídos a partir da camada raw, então um leitor de dias antigos precisa conhecer o layout de cada período.
- Uma mudança de schema que quebra compatibilidade significa reconstruir os dias afetados a partir da camada raw.
- Custo estimado em `us-east-1`: cerca de US$ 0,54 por mês, US$ 0,22 pelas gravações e US$ 0,32 pela compactação, sem incluir o armazenamento (cálculos abaixo).

### Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Registros por snapshot | cerca de 10.000, ou cerca de 14 milhões por dia | Informado pelo responsável do projeto |
| Tamanho de um arquivo de snapshot | cerca de 200 KiB | Informado pelo responsável do projeto |
| Arquivos por dia | 1.440 | Um por minuto |
| Arquivos gravados por mês | 44.640 | Um por minuto, em um mês de 31 dias |
| Tamanho da task de compactação | 1 vCPU e 4 GB | Assumido; não medido |
| Duração da compactação diária | 10 minutos | Assumido; não medido |
| Preços do Fargate | US$ 0,04048 por vCPU-hora e US$ 0,004446 por GB-hora | Assumido; a confirmar na página oficial da AWS |
| Preço de um PUT | US$ 0,005 por 1.000 | Assumido; a confirmar na página oficial da AWS |
| Preço de um GET | US$ 0,0004 por 1.000 | Assumido; a confirmar na página oficial da AWS |
| Preço do armazenamento S3 Standard | US$ 0,023 por GB-mês | Assumido; a confirmar na página oficial da AWS |
| Leituras pelos pipelines em tempo real | não incluídas | Pertencem aos leitores |
| Retenção dos dados | não definida | Ponto em aberto |

### Cálculo do custo das gravações

- PUT: 44.640 arquivos x US$ 0,005 por 1.000 = **US$ 0,22 por mês**

### Cálculo do custo da compactação

Premissa: uma task por dia, 1 vCPU e 4 GB, por 10 minutos, em um mês de 31 dias.

- Computação: 31 x 10 min = 5,17 h x (US$ 0,04048 + 4 x US$ 0,004446) = US$ 0,30
- Leituras: 44.640 GET x US$ 0,0004 por 1.000 = US$ 0,02
- Os 31 arquivos compactados por mês e as exclusões são desprezíveis.
- **Total: US$ 0,32 por mês**

### Cálculo do custo do armazenamento

- Um dia: 1.440 x 200 KiB = 281 MiB. Um mês de dados: cerca de 8,2 GiB x US$ 0,023 = US$ 0,19 por mês para cada mês retido.
- Um ano de dados: cerca de 100 GiB x US$ 0,023 = cerca de US$ 2,31 por mês.

A retenção não está definida, e o tamanho após a compactação não foi estimado, então o armazenamento não está incluído no total.

## Pontos em aberto

- Como um backfill de um dia que já foi compactado substitui seus snapshots.
- Se o arquivo compactado é ordenado, por tempo ou por veículo, e quão bem o DuckDB poda com essa ordenação.
- Como os leitores em tempo real encontram os arquivos de uma janela sem a partição de hora, e seu tempo de leitura, a ser medido.
- Onde a compactação executa, uma task ECS agendada ou uma Lambda, e seu tamanho e duração, a serem medidos.
- O caminho e o layout do arquivo compactado.
- Retenção da camada trusted das posições, e se os dias mais antigos passam para uma classe de armazenamento mais fria.
- Armazenamento dos dados em quarentena.

## Referências

- [Modelo de consistência de dados do Amazon S3 (AWS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Otimizar dados, Amazon Athena (AWS)](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
