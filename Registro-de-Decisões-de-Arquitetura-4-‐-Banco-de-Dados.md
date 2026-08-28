# Registro de Decisões de Arquitetura II ‐ Banco de Dados

### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 24/07/2026**

## ADR-015 - SGBD

### Contexto

O documento de requisitos original (NF021) já sugeria banco de dados relacional com suporte a transações ACID, citando PostgreSQL ou equivalente. Além disso, duas decisões arquiteturais já fechadas pressupõem, implicitamente, capacidades específicas do PostgreSQL:

- O **ADR-002** apoiou o isolamento multi-tenant (município → unidade de saúde) em **Row-Level Security (RLS)** como reforço, na camada de banco de dados, da fronteira de tenant - RLS declarativo nativo é uma característica específica do PostgreSQL, sem equivalente direto em outros SGBDs relacionais amplamente usados.
- O **ADR-004** apoiou o worker do *outbox pattern* em **`LISTEN/NOTIFY`** do PostgreSQL, para reduzir a latência entre a gravação de um evento e seu processamento, sem exigir infraestrutura de mensageria externa nem polling puro.
- O **ADR-008** apoiou o controle de concorrência em operações de estoque em **`SELECT ... FOR UPDATE`**, um mecanismo padrão de bloqueio de linha bem suportado pelo PostgreSQL.

Este ADR avalia se o PostgreSQL deve ser confirmado como SGBD, ou se alguma alternativa (SQLite, MariaDB/MySQL, ou um banco NoSQL orientado a documentos) apresenta vantagem suficiente para justificar reabrir as decisões acima.

#### Opções avaliadas

**A - PostgreSQL**

Vantagens: suporte nativo a Row-Level Security, preservando integralmente o reforço de isolamento de tenant definido no ADR-002. Suporte nativo a `LISTEN/NOTIFY`, preservando o mecanismo de outbox de baixa latência definido no ADR-004 sem infraestrutura adicional. Suporte robusto a transações ACID e a `SELECT ... FOR UPDATE`, conforme já utilizado no ADR-008. Explicitamente sugerido pelo NF021 do documento de requisitos original. Gratuito, open source, com custo de hospedagem compatível com a restrição de custo mínimo da fase pré-receita (ADR-001, ADR-002).

Desvantagens: nenhuma identificada como relevante neste contexto - é a opção sobre a qual os ADRs anteriores já foram desenhados.

**B - SQLite**

Vantagens: custo de infraestrutura mínimo - o banco é um arquivo, sem processo de servidor dedicado.

Desvantagens: modelo de bloqueio a nível de arquivo/banco para escrita, não bloqueio de linha, incompatível com o modelo de múltiplos municípios/unidades escrevendo no mesmo banco físico simultaneamente, conforme o roadmap B2G confirmado no ADR-001/ADR-002. Não possui RLS nativo, o que exigiria que o isolamento de tenant do ADR-002 dependesse inteiramente de disciplina de aplicação, perdendo a camada de reforço que justificou parte daquela decisão. Não possui `LISTEN/NOTIFY`, reduzindo o outbox do ADR-004 a polling puro. Adequado a aplicações embarcadas ou de usuário único, não ao backend de um produto SaaS B2G multi-tenant.

**C - MariaDB (ou MySQL)**

Vantagens: suporte ACID robusto e maduro, bem suportado por ORMs do ecossistema Node, com custo de hospedagem baixo.

Desvantagens: não possui Row-Level Security declarativo nativo equivalente ao do PostgreSQL - o isolamento de tenant do ADR-002 precisaria ser reimplementado via views parametrizadas ou inteiramente em código de aplicação, perdendo a camada de reforço de segurança que fundamentou parte daquela decisão. Não possui equivalente a `LISTEN/NOTIFY`, exigindo polling puro ou uma ferramenta externa de captura de mudanças (ex.: Debezium sobre o binlog) para reduzir a latência do outbox do ADR-004, adicionando infraestrutura sem necessidade no cenário do PostgreSQL.

**D - NoSQL orientado a documentos (ex.: MongoDB)**

Vantagens: schema flexível, boa história de escalabilidade horizontal.

Desvantagens: o domínio do FarmaUBS é fortemente relacional (medicamentos, lotes, estoque, dispensas e pedidos com integridade referencial real, exigindo junções para os indicadores de RF018/RF019), tornando a modelagem em documentos uma fonte de desnormalização manual e complexidade adicional de consistência para uma equipe majoritariamente júnior. Contraria diretamente o NF021 do documento de requisitos original, que exige banco de dados relacional com suporte a transações ACID. Não possui equivalente a RLS declarativo nem a `LISTEN/NOTIFY` no sentido utilizado pelos ADRs anteriores.

### Decisão

Confirmar **PostgreSQL** como SGBD do FarmaUBS.

A confirmação preserva integralmente as decisões já tomadas nos ADR-002 (Row-Level Security), ADR-004 (`LISTEN/NOTIFY` para o outbox pattern) e ADR-008 (`SELECT ... FOR UPDATE` para controle de concorrência), atende diretamente ao NF021 do documento de requisitos original, e mantém compatibilidade com a restrição de custo mínimo de infraestrutura estabelecida desde o ADR-001. As alternativas avaliadas exigiriam reabrir e enfraquecer decisões de segurança e de arquitetura já fechadas, sem apresentar vantagem que compense essa perda no contexto atual do produto.

### Consequências

**Positivas**
- Nenhuma decisão anterior precisa ser reaberta ou enfraquecida.
- Camada de reforço de isolamento multi-tenant (RLS) e mecanismo de outbox de baixa latência (`LISTEN/NOTIFY`) permanecem disponíveis nativamente, sem infraestrutura ou biblioteca adicional.
- Conformidade direta com o requisito não-funcional NF021 do documento de requisitos original.

**Negativas / trade-offs assumidos**
- Nenhum trade-off novo é introduzido por esta decisão - ela é uma confirmação e formalização de premissas já assumidas implicitamente pelos ADR-002, ADR-004 e ADR-008.

### Revisão

Esta decisão deve ser revisitada caso surja, no futuro, uma necessidade de escalabilidade horizontal de escrita muito além do que o PostgreSQL suporta de forma direta (cenário não projetado no horizonte de planejamento atual), ou caso uma parte específica e isolada do domínio venha a se beneficiar genuinamente de um modelo de dados não-relacional, sem que isso implique substituir o SGBD principal do sistema.

### Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (restrição de custo mínimo de infraestrutura)
- [[ADR-002|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy (Row-Level Security)
- [[ADR-004|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (`LISTEN/NOTIFY` para o outbox pattern)
- [[ADR-008|Registro de Decisões de Arquitetura II ‐ Backend#adr-008---consistência-transacional-em-operações-de-estoque]] - Consistência transacional em operações de estoque (`SELECT ... FOR UPDATE`)
- [ADR-016](#adr-016---modelagem-multi-tenant-no-banco) - Modelagem multi-tenant no banco
- [ADR-017](#adr-017---estratégia-de-particionamentoarquivamento-de-histórico) - Estratégia de particionamento/arquivamento de histórico

## ADR-016 - Modelagem multi-tenant no banco

### Contexto

O ADR-002 definiu isolamento multi-tenant row-level, reforçado por Row-Level Security (RLS) do PostgreSQL, com fronteira primária em `municipio_id` e fronteira secundária em `unidade_id`. O ADR-015 confirmou PostgreSQL como SGBD, com base parcialmente no suporte nativo a RLS. Este ADR resolve três sub-decisões necessárias para transformar essas escolhas em schema de banco de dados concreto.

#### Sub-decisão A - Propagação do contexto de tenant para a política de RLS

A política de RLS precisa saber, a cada consulta, qual é o `municipio_id`/`unidade_id` da sessão atual para aplicar o filtro. Isso exige um mecanismo explícito de propagação desse contexto do código de aplicação para o banco.

**Opções avaliadas:**

- **Variável de sessão via `SET LOCAL`** - um interceptor do NestJS lê o escopo de tenant da sessão do usuário (ADR-006) e executa `SET LOCAL app.current_municipio_id = '...'` (e equivalente para `unidade_id`, quando aplicável) no início de cada transação; a política RLS compara a coluna de tenant contra `current_setting('app.current_municipio_id')`. Vantagens: padrão idiomático de RLS em PostgreSQL, bem documentado; `SET LOCAL` é escopado à transação, seguro mesmo com connection pooling, pois não vaza para a próxima transação que reutilizar a mesma conexão; ponto único de aplicação (o interceptor), facilmente auditável em revisão de código; comportamento fail-closed - na ausência do contexto de sessão, a política RLS bloqueia o acesso por padrão, reforçando a segurança mesmo em caso de esquecimento. Desvantagem: exige disciplina de garantir que todo acesso a dados passe pelo interceptor; scripts administrativos ad-hoc fora desse fluxo precisam de tratamento explícito.
- **Papel (role) de banco por município** - descartada por reintroduzir, na prática, a lógica de schema-per-tenant/database-per-tenant já rejeitada por custo e overhead operacional no ADR-002.
- **RLS comparando apenas contra parâmetro passado em cada query, sem contexto de sessão no banco** - descartada por não constituir RLS de fato, apenas um filtro de aplicação disfarçado, perdendo a característica de segunda camada de defesa independente da aplicação que fundamentou a escolha de RLS no ADR-002.

**Decisão**: adotar variável de sessão via `SET LOCAL`, propagada por um interceptor centralizado no backend, aplicado a toda transação antes de qualquer consulta a tabelas com política de RLS.

#### Sub-decisão B - Estrutura de chave para tabelas multi-tenant

**Opções avaliadas:**

- **Chave primária simples (`id UUID`) com `municipio_id` como coluna comum, RLS como única barreira de isolamento** - vantagem: schema simples, joins convencionais, baixa curva de aprendizado para a equipe júnior de backend e de banco. Desvantagem: em caso de falha de RLS (erro de configuração, conexão que contorne a política por engano), nada na estrutura do schema impede, por si só, um join cruzando tenants.
- **Chave composta (`municipio_id`, `id`) como chave primária, com chaves estrangeiras também compostas incluindo `municipio_id`** - vantagem: defesa em profundidade adicional, tornando estruturalmente impossível um join cruzar `municipio_id`s diferentes, independentemente do estado do RLS. Desvantagem: aumenta significativamente a complexidade de todo o schema - toda chave estrangeira, todo índice e toda consulta precisam carregar `municipio_id` explicitamente, gerando atrito real no dia a dia de uma equipe majoritariamente júnior, sem contrapartida clara diante de um RLS já adotado especificamente para não depender de disciplina manual.

**Decisão**: adotar chave primária simples (`id UUID`) com `municipio_id` (e `unidade_id`, quando aplicável) como colunas de escopo indexadas, sem chave composta. O RLS definido na sub-decisão A é o mecanismo primário de isolamento; adicionar chaves compostas seria redundância de complexidade desproporcional ao nível de risco real do produto nesta fase, na mesma linha de raciocínio que já levou à rejeição de micro-serviços (ADR-001) e de ferramental tático completo de DDD (ADR-003).

#### Sub-decisão C - Catálogo de medicamentos: compartilhado ou por tenant

O NF016 do documento de requisitos exige suporte à nomenclatura da RENAME (Relação Nacional de Medicamentos Essenciais, comum a todos os municípios) com possibilidade de personalização para a REMUME (Relação Municipal de Medicamentos Essenciais, específica de cada cliente).

**Opções avaliadas:**

- **Catálogo em duas camadas**: uma tabela de referência nacional (RENAME), global, sem `municipio_id`, e uma tabela de catálogo local por tenant, referenciando a tabela de referência e permitindo customização municipal (REMUME) - vantagem: atende ao NF016 de forma direta; permite pré-carregar a RENAME inteira no onboarding de um novo município cliente, um diferencial de produto concreto dado o roadmap comercial de expansão para múltiplas prefeituras (ADR-001); o catálogo de referência nacional não é dado sensível nem multi-tenant, ficando naturalmente fora do escopo de RLS. Desvantagem: exige modelagem inicial de duas tabelas em vez de uma.
- **Tabela única `medicamentos`, tenant-scoped, com código RENAME armazenado como campo texto solto** - vantagem: modelagem inicial mais simples. Desvantagem: perde a padronização nacional e a possibilidade de onboarding acelerado; cada novo município cliente começaria com catálogo vazio, exigindo recadastro manual de centenas de medicamentos.

**Decisão**: adotar o catálogo em duas camadas - tabela de referência nacional (RENAME), global e fora do escopo de RLS, e tabela de catálogo local por município, referenciando a tabela nacional e permitindo customização REMUME. O esforço adicional de modelagem é pequeno frente ao ganho concreto de onboarding acelerado de novos clientes.

### Decisão consolidada

1. O contexto de tenant (`municipio_id`/`unidade_id`) é propagado a cada transação via `SET LOCAL`, aplicado por um interceptor centralizado no backend, sobre o qual as políticas de RLS das tabelas multi-tenant se apoiam.
2. Tabelas multi-tenant utilizam chave primária simples (`id UUID`), com `municipio_id`/`unidade_id` como colunas de escopo indexadas - sem chave composta.
3. O catálogo de medicamentos é modelado em duas camadas: uma tabela de referência nacional (RENAME), global e fora do escopo de RLS, e uma tabela de catálogo local por município, referenciando a nacional e permitindo customização REMUME.

### Consequências

**Positivas**
- Mecanismo de propagação de contexto de tenant idiomático, seguro sob connection pooling e com comportamento fail-closed em caso de esquecimento.
- Schema de complexidade proporcional ao risco real do produto nesta fase, sem redundância desnecessária de chaves compostas.
- Onboarding de novos municípios clientes pode ser acelerado com a RENAME pré-carregada, um diferencial de produto direto derivado da modelagem do catálogo.

**Negativas / trade-offs assumidos**
- A ausência de chave composta significa que o isolamento de tenant depende inteiramente da correta configuração e manutenção das políticas de RLS - reforça a necessidade de revisão de código disciplinada sobre qualquer mudança nas políticas de RLS ou no interceptor de propagação de contexto.
- Scripts administrativos ou de manutenção que precisem operar fora do fluxo normal da aplicação precisam de tratamento explícito de propagação de contexto (ou de um papel de banco com bypass de RLS documentado e restrito), para não serem bloqueados indevidamente pelo comportamento fail-closed.

### Revisão

Esta decisão deve ser revisitada caso:
- Seja identificada uma falha de RLS em produção que exponha dados entre tenants, situação em que a introdução de chaves compostas (sub-decisão B) passaria a ser reavaliada como defesa em profundidade adicional.
- O modelo de catálogo em duas camadas se mostre insuficiente para alguma necessidade de customização municipal não prevista pelo NF016 original.

### Decisões relacionadas
- [[ADR-002|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy (row-level, RLS)
- [[ADR-003|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (interceptor de propagação de contexto como parte do adaptador de repositório)
- [[ADR-006|Registro de Decisões de Arquitetura II ‐ Backend#adr-006---modelo-de-autenticação-e-autorização]] - Modelo de autenticação e autorização (origem do escopo de tenant na sessão)
- [ADR-015](#adr-015---sgbd) - SGBD (PostgreSQL, suporte nativo a RLS)
- [ADR-017](#adr-017---estratégia-de-particionamentoarquivamento-de-histórico) - Estratégia de particionamento/arquivamento de histórico

## ADR-017 - Estratégia de particionamento de histórico

### Contexto

As tabelas de histórico do FarmaUBS - dispensas (RF010, RF012), movimentações de estoque (RF008, RF009, RF011) e log de auditoria (RF028, NF018) - crescem continuamente ao longo da operação do sistema e, dado o roadmap de expansão para múltiplos municípios (ADR-001), podem atingir volume relevante em poucos anos de operação.

Este ADR tem escopo deliberadamente reduzido: não decide a estratégia completa de retenção, expurgo ou arquivamento em armazenamento frio (isso é responsabilidade do ADR-018, ainda não priorizado). O objetivo aqui é decidir apenas **a chave de particionamento futura** dessas tabelas, de forma que elas já nasçam desenhadas corretamente - trocar a chave de particionamento de uma tabela após ela já conter dados de produção exige uma migração de schema custosa e arriscada, o que este ADR busca evitar por antecipação.

Critério de decisão: a chave de particionamento deve refletir o padrão real de consulta mais comum sobre essas tabelas. Os requisitos funcionais que consultam essas tabelas - RF012 (histórico de dispensas filtrado por período), RF014 (histórico de inventários por período), RF020/RF021 (relatórios por período) e RF028 (log de auditoria filtrado por período) - filtram predominantemente por janela de tempo.

#### Opções avaliadas

**A - Particionamento por tempo (competência mês/ano, sobre a coluna de data da operação)**

Vantagens: alinhado ao padrão de consulta real do domínio, no qual praticamente todos os filtros relevantes sobre essas tabelas são por período. Permite *partition pruning* nativo do PostgreSQL - uma consulta filtrando por um intervalo recente toca apenas as partições relevantes, contribuindo diretamente para o cumprimento de NF007 (consultas em até 2 segundos) e NF008 (relatórios em até 30 segundos) à medida que o histórico cresce ao longo dos anos. Torna a futura implementação de arquivamento (ADR-018) direta: uma partição antiga pode ser desanexada (`DETACH PARTITION`) e movida para armazenamento frio sem afetar partições recentes.

Desvantagens: não contribui para isolamento entre tenants - mas isso não é papel esperado do particionamento neste desenho, já resolvido pelo RLS definido nos ADR-002 e ADR-016.

**B - Particionamento por tenant (`municipio_id`)**

Vantagens: isolaria fisicamente os dados de cada cliente em sua própria partição.

Desvantagens: contradiz diretamente a razão de ser da decisão tomada no ADR-002, que optou por isolamento row-level reforçado por RLS especificamente para evitar o overhead operacional de estruturas físicas por tenant (alternativa já comparada e rejeitada naquele ADR frente a schema-per-tenant). Particionar por `municipio_id` recriaria esse overhead em outra camada, exigindo criação de nova partição a cada novo município cliente. Não beneficia o padrão de consulta real do sistema, que filtra predominantemente por período, não por tenant isoladamente.

**C - Particionamento composto (`municipio_id` + período)**

Vantagens: nenhuma vantagem adicional identificada sobre a opção A isoladamente, dado que o isolamento de tenant já é resolvido pelo RLS.

Desvantagens: combina a complexidade de gerenciamento de partição por cliente (desvantagem da opção B) com a granularidade de tempo (já suficiente na opção A), sem benefício adicional. Complexidade desproporcional ao estágio atual do produto, na mesma linha de raciocínio que já levou à rejeição de chaves compostas de tenant no ADR-016.

**D - Não definir chave de particionamento agora, decidindo apenas quando o volume justificar**

Vantagens: nenhum esforço de modelagem adicional no curto prazo.

Desvantagens: é exatamente o risco que este ADR existe para evitar - sem uma coluna de data explícita, não-nula e indexada desenhada desde o início como futura chave de partição, uma decisão tardia exigiria reescrever a tabela inteira com o sistema já em produção, a migração custosa que motivou a criação deste ADR.

### Decisão

Adotar **particionamento por tempo (competência mês/ano)**, sobre a coluna de data de cada operação, como chave de particionamento futura das tabelas `dispensas`, `movimentacoes_estoque` e `log_auditoria`, com as seguintes definições:

- Cada uma dessas tabelas deve possuir, desde a sua criação, uma coluna de data explícita e não-nula (a própria coluna de timestamp da operação, ou uma coluna de competência derivada dela), desenhada como a futura chave de partição.
- Um índice sobre essa coluna é criado desde o início, o que já produz parte do ganho de desempenho de consulta por período mesmo antes de o particionamento físico ser ativado.
- A **implementação física do particionamento declarativo nativo do PostgreSQL permanece adiada** nesta fase - o volume de dados atual não a justifica. A conversão para tabela particionada de fato é registrada como gatilho de revisão explícito (ver seção "Revisão"), a ser executada quando o ADR-018 (retenção/arquivamento) for priorizado, ou quando o volume de linhas atingir um patamar mensurável que comprometa o desempenho de consulta.

### Consequências

**Positivas**
- As tabelas de histórico nascem desenhadas corretamente para uma futura conversão em tabelas particionadas, sem exigir migração custosa de schema em produção quando essa necessidade se tornar real.
- Índice sobre a coluna de data já traz parte do ganho de desempenho de consulta por período desde o primeiro sprint, mesmo sem particionamento físico ativo.
- Caminho direto para a implementação do ADR-018 (arquivamento por desanexação de partições antigas), quando esse ADR for priorizado.

**Negativas / trade-offs assumidos**
- O ganho de desempenho do *partition pruning* em si só se realiza quando o particionamento físico for de fato ativado - até lá, o benefício desta decisão é limitado ao índice sobre a coluna de data e à ausência de necessidade de migração futura.
- Fica sob responsabilidade do time de arquitetura monitorar o crescimento real dessas tabelas para acionar o gatilho de revisão no momento adequado, evitando que a ativação do particionamento físico seja postergada além do necessário.

### Revisão

Esta decisão deve ser revisitada, com prioridade para conversão em tabela particionada de fato, quando ocorrer pelo menos uma das seguintes condições:
- O ADR-018 (política de retenção e expurgo de dados) for priorizado para discussão e implementação.
- O volume de linhas de qualquer uma das tabelas `dispensas`, `movimentacoes_estoque` ou `log_auditoria` atingir um patamar que comece a comprometer, de forma mensurável, o cumprimento de NF007 ou NF008.

### Decisões relacionadas
- [[ADR-002|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy (isolamento resolvido por RLS, não por particionamento)
- [ADR-015](#adr-015---sgbd) - SGBD (PostgreSQL, suporte nativo a particionamento declarativo)
- [ADR-016](#adr-016---modelagem-multi-tenant-no-banco) - Modelagem multi-tenant no banco (chave primária simples, sem chave composta)
- [ADR-018](#adr-018---política-de-retenção-e-expurgo-de-dados-pessoais-LGPD) - Política de retenção e expurgo de dados pessoais (LGPD) - ainda não priorizado

## ADR-018 - Política de retenção e expurgo de dados pessoais (LGPD)

## ADR-019 - Estratégia de cache

### Contexto

Os dashboards de indicadores (RF018) e a curva ABC (RF019) exibem dados calculados - consumo médio diário e mensal, tempo médio de permanência em prateleira, cobertura de estoque em dias, classificação ABC - não simples leituras diretas de tabela. O NF007 exige carregamento do dashboard em até 3 segundos e retorno de consultas/filtros em até 2 segundos, para bases de até 12 meses de histórico.

Com a volumetria atual (poucas UBSs parceiras, teto de planejamento de algumas centenas de requisições simultâneas, conforme já caracterizado desde a fase de levantamento de requisitos arquiteturais), é provável que consultas diretas ao PostgreSQL, mesmo recalculando os indicadores a cada requisição, já atendam ao NF007 sem necessidade de cache. No entanto, o NF007 é um requisito contínuo, não uma validação pontual - à medida que o histórico cresce ao longo dos anos (motivação da própria estratégia de particionamento do ADR-017), consultas de agregação sobre os indicadores tendem a ficar mais custosas.

#### Opções avaliadas

**A - Sem cache, consulta direta ao PostgreSQL a cada requisição**

Vantagens: nenhuma infraestrutura nova; nenhuma complexidade de invalidação de cache, historicamente uma fonte comum de erro em software; dado sempre atualizado, sem risco de exibir indicador desatualizado ao farmacêutico. Com os índices já antecipados no ADR-017 (coluna de data indexada) e a volumetria atual, atende provavelmente ao NF007 sem esforço adicional no curto prazo.

Desvantagens: o tempo de consulta tende a crescer com o volume de histórico acumulado ao longo dos anos, podendo eventualmente comprometer o NF007 sem nenhuma camada de mitigação prevista desde já.

**B - Cache de aplicação em memória (in-process, ex.: `cache-manager` do NestJS, sem Redis)**

Vantagens: nenhuma infraestrutura nova - executa dentro do próprio processo Node.js já decidido no ADR-005. Resolve o caso de uso mais comum: o mesmo farmacêutico atualizando repetidamente a mesma tela de dashboard em um curto intervalo de tempo. Simples de implementar e de remover, caso se mostre desnecessário.

Desvantagens: o cache não é compartilhado entre múltiplas instâncias da aplicação, caso ela venha a ser escalada horizontalmente no futuro - cada instância manteria seu próprio cache, potencialmente inconsistente entre si. O cache é perdido a cada reinício do container - aceitável, dado que os dados armazenados são inteiramente recalculáveis a partir do banco de dados, não constituindo perda de informação.

**C - Redis dedicado**

Vantagens: cache compartilhado entre múltiplas instâncias da aplicação, caso essa necessidade venha a existir; suporta mecanismos de invalidação mais sofisticados (pub/sub, TTL granular por chave).

Desvantagens: introduz infraestrutura nova - mais um serviço para operar, monitorar e manter na VPS de custo mínimo definida no ADR-021, sem justificativa de necessidade real no cenário atual. Resolve um problema de escala horizontal que o ADR-001 já caracterizou como não necessário nesta fase, dado o teto de volumetria projetado.

### Decisão

Adotar **cache de aplicação em memória** (opção B), com **TTL curto (60 a 120 segundos)**, aplicado especificamente aos endpoints de indicadores e dashboard definidos em RF018 e RF019.

Esta escolha equilibra proporcionalidade entre custo e benefício: é mais barato e operacionalmente mais simples que Redis - que resolveria um problema de escala horizontal inexistente no cenário atual - e mais resiliente ao crescimento contínuo do volume de histórico do que a ausência total de cache, amortecendo o custo crescente de consultas de agregação sem introduzir infraestrutura adicional.

### Consequências

**Positivas**
- Redução do custo de consultas de agregação repetidas em curtos intervalos de tempo, sem infraestrutura adicional.
- Nenhuma complexidade de invalidação distribuída de cache, dado que o TTL curto naturalmente expira o dado sem necessidade de mecanismo explícito de invalidação.
- Mitigação parcial e antecipada do risco de degradação de desempenho à medida que o histórico cresce ao longo dos anos, sem custo de infraestrutura hoje.

**Negativas / trade-offs assumidos**
- Um indicador exibido pode estar até 60–120 segundos desatualizado em relação ao estado real do banco de dados - aceitável dado que os indicadores de RF018/RF019 são de natureza analítica e gerencial, não operações que exigem consistência imediata.
- Caso a aplicação venha a ser escalada horizontalmente no futuro (múltiplas réplicas atrás de um balanceador de carga), o cache em memória por instância deixa de ser suficiente, exigindo reavaliação desta decisão.

### Revisão

Esta decisão deve ser revisitada caso:
- A aplicação passe a ser executada em múltiplas instâncias/réplicas simultâneas, cenário em que o cache em memória por instância se torna insuficiente e a introdução de Redis passa a se justificar.
- O tempo de consulta dos indicadores, mesmo com o cache em memória, comece a comprometer o cumprimento do NF007 de forma mensurável, à medida que o histórico cresce.

### Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (ausência de necessidade de escala horizontal nesta fase)
- [[ADR-005|Registro de Decisões de Arquitetura II ‐ Backend#adr-005---linguagem-e-framework-do-backend]] - Linguagem e framework do backend (NestJS, suporte nativo a cache em memória)
- [ADR-017](#adr-017---estratégia-de-particionamentoarquivamento-de-histórico) - Estratégia de particionamento de histórico (crescimento de volume que motiva esta decisão)
- ADR-021 - Provedor de nuvem e topologia de hospedagem (restrição de custo mínimo de infraestrutura)


