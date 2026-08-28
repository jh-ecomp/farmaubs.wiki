# Arquitetura de Software

### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 20/07/2026**

## ADR-001 - Estilo de decomposição e comunicação da arquitetura

### Contexto

O FarmaUBS está em fase de validação de produto: será implantado gratuitamente em UBSs parceiras de Parnaíba-PI, com plano comercial futuro de venda institucional (B2G) para a Secretaria Municipal de Saúde, cobrindo todas as unidades do município com farmácia, e potencial expansão para outras prefeituras.

Características relevantes do contexto atual:

- **Volumetria**: concorrência muito baixa dentro de cada unidade (tipicamente 1 farmacêutico, poucos em unidades hospitalares). A escala total projetada para os próximos anos é da ordem de algumas centenas de requisições simultâneas, não havendo cenário realista de dezenas de milhares de usuários simultâneos no horizonte de planejamento.
- **Orçamento**: fase pré-receita, sem contrato institucional de nuvem definido. Prioridade explícita de custo mínimo de infraestrutura.
- **Equipe**: equipe de desenvolvimento pequena, sem necessidade organizacional de deploys independentes por domínio de negócio.
- **Natureza do domínio**: a maior parte das funcionalidades (RF001–RF028) é composta por operações CRUD transacionais com regras de negócio síncronas (registrar entrada, registrar dispensa, gerar pedido, consultar dashboard). Um subconjunto menor de funcionalidades (alertas - RF022, RF023, RF024 - e geração de relatórios - RF020, RF021) se beneficia de processamento assíncrono/desacoplado.
- **Necessidade de consistência transacional forte**: operações de estoque devem ser auditáveis de forma imutável e atômica (NF018), o que favorece transações ACID locais em vez de consistência eventual entre serviços distribuídos.

Foram avaliadas três opções de estilo de decomposição e comunicação:

### Opção A - Monolito modular com barramento de eventos interno
Uma única aplicação implantável, organizada internamente em módulos com fronteiras de domínio bem definidas (acesso, medicamentos, estoque/entradas, estoque/saídas, inventário, pedidos, indicadores, alertas, administração). Comunicação majoritariamente síncrona (chamadas diretas entre módulos), com um mecanismo leve de eventos internos (in-process, via *outbox pattern* no próprio banco relacional) reservado para os fluxos que se beneficiam de desacoplamento assíncrono, como disparo de alertas por e-mail e geração de relatórios pesados.

**Vantagens**
- Custo de infraestrutura mínimo - compatível com a restrição orçamentária da fase atual.
- Deploy e operação simples, sem orquestração distribuída.
- Transações ACID nativas entre módulos, atendendo à exigência de auditabilidade imutável (NF018).
- Fronteiras internas de módulo preparam o terreno para extração futura de um serviço isolado, caso algum módulo específico precise escalar de forma independente.

**Desvantagens**
- Não permite deploy independente por módulo - mitigado pelo fato de a equipe ser única e pequena.
- Pode exigir refatoração futura em caso de crescimento comercial muito além do cenário projetado - mitigado por manter os módulos internamente desacoplados desde o início.

### Opção B - Micro-serviços
Decomposição do sistema em serviços independentes por domínio de negócio, com deploy, escalabilidade e bancos de dados próprios (ou isolados) por serviço.

**Vantagens**
- Escalabilidade e deploy independentes por serviço.
- Isolamento de falhas entre domínios.

**Desvantagens**
- Custo de infraestrutura multiplicado (múltiplos serviços, gateway, possível service mesh), incompatível com a restrição de custo mínimo da fase atual.
- Complexidade operacional (observabilidade distribuída, consistência eventual, versionamento de contratos entre serviços) sem contrapartida na volumetria real projetada.
- Aumenta significativamente o tempo até a entrega do primeiro piloto funcional.

### Opção C - Arquitetura orientada a eventos (event-driven) com broker externo
Uso de um barramento de mensageria externo (ex.: Kafka, RabbitMQ) como espinha dorsal de comunicação entre componentes do sistema.

**Vantagens**
- Bom encaixe pontual para os fluxos de alerta e geração de relatórios.

**Desvantagens**
- Desproporcional como estilo arquitetural principal, dado que a maior parte do domínio é CRUD transacional síncrono, não um fluxo de eventos complexo.
- Introduz mais uma peça de infraestrutura a operar e pagar, contrariando a restrição de custo mínimo da fase atual.

### Decisão

Adotar **monolito modular** como estilo de decomposição da aplicação, com um mecanismo leve de **eventos internos (in-process)** - implementado via *outbox pattern* no banco relacional, sem broker externo - reservado exclusivamente para os fluxos que se beneficiam de desacoplamento assíncrono: disparo de alertas (RF022, RF023, RF024) e geração de relatórios pesados (RF020, RF021).

Os módulos internos devem ser organizados com fronteiras de domínio explícitas e comunicação entre módulos mediada por interfaces bem definidas (ver ADR-003, sobre arquitetura hexagonal), de modo a preservar a possibilidade de extração futura de um módulo como serviço independente, caso a volumetria real venha a justificar tal mudança.

Esta decisão deve ser revisitada caso ocorra pelo menos uma das seguintes condições:
- Crescimento da base de clientes muito além do cenário atualmente projetado (múltiplas dezenas de municípios em operação simultânea com alta concorrência).
- Necessidade comprovada de escalar um módulo específico de forma isolada, com evidência de que o módulo é o gargalo de desempenho do monolito.
- Necessidade organizacional de deploys independentes por equipe, decorrente de crescimento da equipe de desenvolvimento.

### Consequências

**Positivas**
- Infraestrutura inicial de baixo custo, compatível com a fase de validação gratuita do produto.
- Simplicidade operacional para uma equipe pequena.
- Consistência transacional forte nas operações de estoque, atendendo diretamente a NF018.
- Caminho de evolução preservado: módulos internos bem delimitados podem ser extraídos individualmente no futuro, sem exigir reescrita completa do sistema.

**Negativas / trade-offs assumidos**
- Escalabilidade horizontal, quando necessária, ocorrerá inicialmente por replicação da aplicação inteira (múltiplas instâncias do monolito atrás de um balanceador de carga), não por escalonamento seletivo de módulos específicos.
- Disciplina de engenharia é necessária para manter as fronteiras internas dos módulos limpas - sem essa disciplina, o monolito modular tende a degradar para um "monolito espaguete" ao longo do tempo. Esse risco é meritório o suficiente para ser reforçado pelo ADR-003.

## Decisões relacionadas
- [ADR-002](#adr-002---estratégia-de-multi-tenancy) - Estratégia de multi-tenancy (município → unidade de saúde)
- [ADR-003](#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters) - Arquitetura interna do backend: Hexagonal + Ports & Adapters
- [ADR-004](#adr-004---estratégia-de-comunicação-entre-módulos-internos) - Estratégia de comunicação entre módulos internos

## ADR-002 - Estratégia de multi-tenancy

### Contexto

O modelo de negócio confirmado no ADR-001 estabelece duas fases: implantação gratuita em UBSs parceiras de Parnaíba-PI (validação de produto) seguida de venda institucional (B2G) à Secretaria Municipal de Saúde, cobrindo todas as unidades do município com farmácia, com potencial expansão futura para outras prefeituras.

Isso cria duas fronteiras de isolamento de natureza distinta, que precisam ser tratadas separadamente:

- **Fronteira primária (tenant de contrato)**: o **município**. Cada prefeitura/Secretaria de Saúde é uma cliente distinta, com responsabilidade legal e contratual própria sobre seus dados. É a fronteira relevante para cobrança, onboarding/offboarding de clientes e para exigências legais de segregação de dados entre clientes, caso venham a existir.
- **Fronteira secundária (escopo operacional)**: a **unidade de saúde** dentro de um mesmo município. Os dados de diferentes UBSs pertencem ao mesmo cliente (a prefeitura), então o isolamento entre unidades é primariamente uma questão de **autorização** (RBAC), não de segregação física de dados - o próprio NF015 do documento de requisitos já prevê acesso cruzado autorizado pelo Administrador.

Não há, no momento desta decisão, exigência contratual ou legal conhecida de segregação física de dados entre municípios clientes. Essa condição é um gatilho explícito de revisão desta decisão (ver seção "Revisão").

Foram avaliadas três opções para a fronteira primária (município):

#### Opção A - Row-level (schema único compartilhado)
Todas as tabelas multi-tenant carregam uma coluna `municipio_id`. Um único banco de dados atende todos os clientes, com a segregação garantida por filtro de aplicação e por Row-Level Security (RLS) nativo do PostgreSQL.

**Vantagens**
- Infraestrutura de menor custo possível - uma única instância de banco atende todos os clientes.
- Migrações de schema executam uma única vez, independentemente do número de municípios atendidos.
- Compatível com o monolito modular decidido no ADR-001.
- RLS no próprio banco reduz o risco de vazamento de dados entre clientes por falha na camada de aplicação, ao tornar a política de isolamento parte do motor de banco de dados.

**Desvantagens**
- Isolamento lógico, não físico - uma falha grave de configuração de RLS tem raio de dano maior do que nas demais opções.
- Risco teórico de *noisy neighbor* (um cliente de uso muito acima da média afetando performance dos demais) - irrelevante na volumetria atual.

#### Opção B - Schema-per-tenant
Um schema PostgreSQL dedicado por município, com as mesmas tabelas replicadas em cada schema.

**Vantagens**
- Isolamento mais forte que row-level sem o custo de instâncias de banco separadas.
- Exportação ou expurgo completo dos dados de um cliente (LGPD, NF019, offboarding) torna-se trivial - corresponde à remoção de um schema inteiro.

**Desvantagens**
- Toda migração de schema precisa ser executada uma vez por município a cada deploy, com overhead operacional crescendo linearmente com a base de clientes.
- Complexidade adicional de gerenciamento de pool de conexões e ORM com N schemas dinâmicos.
- Sem ganho prático na fase atual (um único município no piloto).

#### Opção C - Database-per-tenant
Uma instância ou cluster de banco de dados dedicado por município.

**Vantagens**
- Isolamento máximo, sem risco de *noisy neighbor*, com offboarding e portabilidade de dados triviais.

**Desvantagens**
- Custo de infraestrutura multiplicado por cliente, incompatível com a restrição de custo mínimo da fase pré-receita.
- Overhead operacional (backup, monitoramento, migrações) escalando linearmente com o número de clientes, sem justificativa de volumetria atual.

### Decisão

Adotar **isolamento row-level** como estratégia de multi-tenancy para a fronteira primária (município), com as seguintes definições:

- Toda tabela cujo dado pertença a um cliente específico carrega uma coluna `municipio_id`, obrigatória e indexada.
- A segregação entre municípios é reforçada por **Row-Level Security (RLS) do PostgreSQL**, de modo que a política de isolamento não dependa exclusivamente de disciplina na camada de aplicação.
- A fronteira secundária (unidade de saúde) é resolvida por uma coluna de escopo `unidade_id` nas tabelas operacionais (estoque, dispensas, pedidos etc.), combinada com controle de acesso baseado em perfil (RBAC), conforme já previsto em NF009/NF015 do documento de requisitos. Não há segregação física entre unidades do mesmo município.
- O acesso cruzado entre unidades, quando autorizado pelo Administrador (NF015), é implementado como uma exceção explícita na camada de autorização, não como ausência de escopo.

### Consequências

**Positivas**
- Infraestrutura de banco de dados única e de baixo custo, compatível com a fase pré-receita do produto.
- Simplicidade de deploy e migração de schema, alinhada ao monolito modular do ADR-001.
- Camada adicional de proteção contra vazamento de dados entre clientes via RLS, independente de eventuais falhas na lógica de aplicação.

**Negativas / trade-offs assumidos**
- Isolamento é lógico, não físico. Caso surja exigência contratual ou legal de segregação física de dados entre municípios clientes, esta decisão precisará ser revisitada (ver seção "Revisão").
- Todo novo desenvolvedor da equipe precisa ser treinado a nunca escrever uma query multi-tenant sem o filtro de `municipio_id`/`unidade_id` - mitigado pela camada de RLS, mas a disciplina na aplicação continua sendo a primeira linha de defesa.
- Uma migração futura para schema-per-tenant ou database-per-tenant, se necessária, exigirá um trabalho de migração de dados não trivial - mitigado por manter o modelo de dados já organizado de forma que a coluna `municipio_id` seja a chave de particionamento natural, facilitando uma eventual migração.

### Revisão

Esta decisão deve ser revisitada caso ocorra pelo menos uma das seguintes condições:

- Surgimento de exigência contratual ou legal (ex.: cláusula de edital de licitação pública) de segregação física de dados entre municípios clientes.
- Evidência mensurável de *noisy neighbor* afetando a experiência de outros clientes.
- Crescimento da base de clientes muito além do cenário atualmente projetado, a ponto de o custo operacional de migrações row-level superar o custo de gerenciar schemas ou instâncias separadas.

### Decisões relacionadas
- [ADR-001](#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura) - Estilo de decomposição e comunicação da arquitetura
- [[ADR-015|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-015---sgbd]] - SGBD (PostgreSQL, pré-requisito para RLS conforme descrito aqui)
- [[ADR-016|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-016---modelagem-multi-tenant-no-banco]] - Modelagem multi-tenant no banco (detalhamento de schema, índices e políticas de RLS)
- [[ADR-018|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-018---política-de-retenção-e-expurgo-de-dados-pessoais-LGPD]] - Política de retenção e expurgo de dados pessoais (LGPD) - ainda não priorizado

## ADR-003 - Arquitetura interna do backend: Hexagonal + Ports & Adapters

### Contexto

O ADR-001 estabeleceu o monolito modular como estilo de decomposição do sistema, organizado internamente em módulos de domínio (acesso, medicamentos, estoque/entradas, estoque/saídas, inventário, pedidos, indicadores, alertas, administração). Naquele ADR foi registrado explicitamente o risco de que, sem disciplina de engenharia, um monolito modular degrade ao longo do tempo para um "monolito espaguete" - módulos acoplados entre si sem fronteiras reais.

O ADR-002 estabeleceu isolamento multi-tenant row-level (`municipio_id`/`unidade_id`) reforçado por Row-Level Security no banco, mas identificou como trade-off que a disciplina de aplicação continua sendo a primeira linha de defesa contra esquecimento do escopo de tenant em alguma consulta.

Este ADR resolve como o código dentro de cada módulo do monolito é organizado, de forma a:
- Impedir vazamento de regra de negócio para dentro de detalhes de infraestrutura (framework, ORM, HTTP, geração de arquivos).
- Criar um ponto único e revisável de aplicação do escopo de tenant.
- Preservar a extraibilidade futura de um módulo como serviço independente, conforme gatilho de revisão deixado em aberto no ADR-001.

Foram avaliadas três opções:

#### Opção A - Camadas tradicionais (Controller → Service → Repository)
**Vantagens**
- Simples, familiar, baixo overhead de abstração, alta produtividade no curto prazo.

**Desvantagens**
- Regra de negócio tende a se misturar com detalhes de infraestrutura dentro dos Services, dificultando testes isolados de domínio e futura extração de módulos.
- Não há um ponto único e óbvio de aplicação do escopo de tenant - cada Service decide isso individualmente, aumentando o risco de esquecimento apesar do RLS do ADR-002.

#### Opção B - Hexagonal / Ports & Adapters
O domínio (regras de negócio) fica isolado atrás de **portas** (interfaces), com **adaptadores** plugáveis para infraestrutura (Postgres, e-mail transacional, geração de PDF/XLSX). O domínio não conhece framework nem banco de dados.

**Vantagens**
- O adaptador de repositório é o único ponto de código que toca o banco de dados, tornando-se o local único e revisável para garantir o escopo `municipio_id`/`unidade_id` - segunda camada de defesa somada ao RLS do ADR-002.
- Módulos com hexágono próprio tornam-se genuinamente extraíveis como serviço independente no futuro - trocar um adaptador interno por um adaptador de rede é uma mudança de borda, não de domínio, atendendo ao gatilho de revisão do ADR-001.

**Desvantagens**
- Mais boilerplate e indireção que a opção A, com curva de aprendizado para quem não conhece o padrão.
- Aplicado com rigor total, pode representar overhead desnecessário para telas puramente CRUD sem regra de negócio relevante.

#### Opção C - Clean Architecture / DDD-lite (hexagonal + casos de uso explícitos + entidades ricas)
**Vantagens**
- Mesmos benefícios da opção B, mais um caso de uso explícito por funcionalidade, mapeando quase 1:1 com os requisitos funcionais do documento (ex.: RF008 → caso de uso `RegistrarRecebimento`), dando rastreabilidade direta entre requisito e código.

**Desvantagens**
- Maior cerimônia das três opções. Ferramental tático completo de DDD (agregados, value objects, domain events em todos os pontos) tende a desacelerar excessivamente uma equipe pequena em fase de validação de produto.

### Decisão

Adotar **arquitetura hexagonal (Ports & Adapters)** como organização interna de cada módulo do monolito, com as seguintes definições:

- O domínio de cada módulo (regras de negócio) é isolado por trás de portas (interfaces) e não depende de framework, ORM ou protocolo de comunicação.
- Adaptadores de infraestrutura (repositório Postgres, envio de e-mail, geração de PDF/XLSX, etc.) implementam essas portas e são os únicos pontos de código que tocam infraestrutura externa.
- O adaptador de repositório é o ponto único responsável por aplicar o escopo de tenant (`municipio_id`/`unidade_id`) em toda consulta e escrita - reforçando, na camada de aplicação, a proteção já garantida pelo RLS definido no ADR-002.
- **Casos de uso explícitos são adotados quando a funcionalidade envolve regra de negócio relevante** (ex.: RF010 - Registrar Dispensa, com aplicação de FEFO; RF015 - Sugestão de Pedido Mensal, com cálculo de ponto de pedido), mapeando o caso de uso ao requisito funcional correspondente para rastreabilidade.
- Para funcionalidades majoritariamente CRUD sem regra de negócio relevante (ex.: cadastro simples de medicamento), não é obrigatória a criação de um caso de uso formal - é aceitável uma passagem direta e simplificada até o adaptador de repositório, evitando abstração artificial.
- O ferramental tático completo de DDD (agregados complexos, value objects generalizados, domain events em todos os pontos) **não é adotado** nesta fase, para evitar over-engineering incompatível com o momento de validação de produto.
- Módulos só se comunicam entre si através das portas de aplicação uns dos outros - nunca acessando diretamente repositório, tabela ou entidade interna de outro módulo. Esta regra é detalhada no ADR-004 e é o mecanismo primário de prevenção do "monolito espaguete" identificado como risco no ADR-001.

### Consequências

**Positivas**
- Regras de negócio testáveis de forma isolada, sem necessidade de banco de dados ou framework web em testes unitários de domínio.
- Ponto único e revisável de aplicação do escopo de tenant, reduzindo o risco de vazamento de dados entre municípios/unidades por esquecimento em código de aplicação.
- Módulos extraíveis como serviço independente no futuro, sem reescrita de regra de negócio - apenas troca do adaptador de borda.
- Rastreabilidade entre requisito funcional (RF00X) e código, para os casos de uso com regra de negócio relevante.

**Negativas / trade-offs assumidos**
- Maior indireção e boilerplate comparado a uma arquitetura em camadas tradicional - a equipe precisa de alinhamento inicial sobre o padrão para não perder produtividade na curva de aprendizado.
- Necessidade de critério deliberado sobre quando criar um caso de uso explícito versus quando permitir passagem direta ao adaptador - sem esse critério documentado, a equipe tende a divergir (uns criando caso de uso para tudo, outros para nada). Este critério fica registrado nesta decisão: regra de negócio relevante → caso de uso explícito; CRUD simples → passagem direta.

### Revisão

Esta decisão deve ser revisitada caso:
- A disciplina de manter módulos comunicando-se apenas por portas se mostre inviável na prática da equipe, exigindo reforço adicional (ex.: linters de arquitetura, testes de dependência entre módulos).
- Algum módulo específico seja de fato extraído como serviço independente, exigindo validação de que a fronteira hexagonal definida foi suficiente para a extração sem retrabalho significativo de domínio.

### Decisões relacionadas
- [ADR-001](#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura) - Estilo de decomposição e comunicação da arquitetura
- [ADR-002](#adr-002---estratégia-de-multi-tenancy) - Estratégia de multi-tenancy (município → unidade de saúde)
- [ADR-004](#adr-004---estratégia-de-comunicação-entre-módulos-internos) - Estratégia de comunicação entre módulos internos

## ADR-004 - Estratégia de comunicação entre módulos internos

### Contexto

O ADR-001 definiu que o FarmaUBS será um monolito modular, com comunicação majoritariamente síncrona entre módulos e um mecanismo leve de eventos internos (in-process, via *outbox pattern*) reservado para os fluxos que se beneficiam de desacoplamento assíncrono: disparo de alertas (RF022, RF023, RF024) e geração de relatórios pesados (RF020, RF021).

O ADR-003 definiu que módulos só se comunicam entre si através das portas de aplicação uns dos outros, nunca acessando diretamente repositório, tabela ou entidade interna de outro módulo - essa é a regra primária de prevenção do "monolito espaguete".

Este ADR resolve os dois mecanismos concretos de comunicação que ficaram em aberto:

**(A)** Como um módulo chama outro de forma síncrona, respeitando a regra de portas do ADR-003.
**(B)** Como funciona, na prática, o mecanismo de eventos assíncronos internos prometido no ADR-001.

Restrição relevante herdada dos ADRs anteriores: nenhuma peça de infraestrutura nova deve ser introduzida além do que já foi decidido (Postgres, definido implicitamente no ADR-002 via RLS e retomado no ADR-003), dado o contexto de custo mínimo da fase pré-receita.

Requisito de confiabilidade relevante: operações de estoque exigem auditabilidade imutável e atômica (NF018), e a perda de um alerta de vencimento de medicamento (RF022) ou de um relatório em processamento (RF020, RF021) não é um risco aceitável em um sistema de saúde pública.

#### Opções avaliadas para comunicação síncrona (A)

**A1 - Chamada direta de porta (injeção de dependência in-process)**

Vantagens: zero overhead de rede/serialização; mantém a transação ACID do banco entre módulos na mesma operação de negócio (crítico para NF018); simples de testar via mock da porta.
Desvantagens: exige disciplina para que a porta exponha apenas o contrato necessário, não a entidade de domínio inteira do módulo chamado.

**A2 - Mediator/bus interno para chamadas request-response**

Vantagens: desacopla quem chama de quem implementa, útil quando muitos módulos chamam a mesma operação.
Desvantagens: para a quantidade de módulos do FarmaUBS (da ordem de uma dezena), é indireção sem benefício real - resolve um problema de escala que o sistema não tem nesta fase.

#### Opções avaliadas para eventos assíncronos internos (B)

**B1 - Outbox transacional no Postgres + worker interno**

O módulo grava, na mesma transação da operação de negócio, uma linha em uma tabela de eventos (ex.: `DispensaRegistrada`, `LoteProximoAoVencimento`). Um worker interno ao próprio processo do monolito lê essa tabela (por polling ou via `LISTEN/NOTIFY` do Postgres) e dispara os handlers correspondentes.

Vantagens: garantia transacional real - o evento só existe se a operação de negócio foi commitada, resolvendo o problema de "evento publicado com transação em rollback" sem broker externo nem padrão saga; nenhuma infraestrutura nova, é uma tabela a mais no Postgres já decidido; idempotência simples via coluna de controle de processamento.
Desvantagens: não é processamento em tempo real estrito - há latência de polling/notify entre o evento ocorrer e ser processado. Irrelevante para este sistema, pois nenhum requisito funcional exige latência sub-segundo nos fluxos de alerta ou relatório.

**B2 - Fila in-memory (ex.: event emitter in-process, sem persistência)**

Vantagens: implementação mais simples que B1, latência mínima.
Desvantagens: não sobrevive a um restart ou crash do processo - um alerta de vencimento ou um relatório em processamento perdido silenciosamente é um problema real de confiabilidade neste domínio, não uma questão cosmética.

### Decisão

**(A) Comunicação síncrona entre módulos**: adotar **chamada direta de porta** (opção A1). Cada módulo expõe suas portas de aplicação (interfaces) como o único ponto de entrada para outros módulos, seguindo a regra já estabelecida no ADR-003. As portas devem expor apenas o contrato estritamente necessário à operação solicitada, nunca a entidade de domínio interna do módulo chamado.

**(B) Eventos assíncronos internos**: adotar **outbox transacional no Postgres com worker interno ao processo do monolito** (opção B1), com as seguintes definições:

- Toda operação de negócio que precise disparar um efeito assíncrono (alerta por e-mail, geração de relatório pesado) grava um evento na tabela de outbox **na mesma transação** da operação de negócio principal.
- Um worker interno ao processo do monolito processa a tabela de outbox de forma assíncrona, sem exigir infraestrutura de mensageria externa.
- Cada evento processado é marcado com um controle de idempotência (ex.: timestamp de processamento), de forma que reprocessamentos por falha do worker não dupliquem efeitos colaterais (ex.: reenvio de e-mail de alerta).
- Este mecanismo é reservado exclusivamente para os fluxos identificados no ADR-001 (alertas e relatórios pesados) - não deve se tornar o meio padrão de comunicação entre módulos, que continua sendo a chamada direta de porta (A1).

### Consequências

**Positivas**
- Nenhuma infraestrutura nova além do Postgres já decidido, mantendo o custo de infraestrutura mínimo da fase pré-receita.
- Garantia transacional real entre a operação de negócio e o evento assíncrono disparado, sem exigir padrão saga ou coordenação distribuída.
- Confiabilidade de que alertas de vencimento e relatórios não são perdidos silenciosamente por crash ou restart do processo.
- Consistente com a regra de comunicação via portas do ADR-003, sem introduzir um mecanismo de indireção (mediator/bus) sem justificativa de escala.

**Negativas / trade-offs assumidos**
- Latência de processamento assíncrono não é sub-segundo - aceitável pois nenhum RF exige isso, mas deve ser considerado explicitamente caso um requisito futuro de notificação em tempo real seja introduzido.
- O worker interno ao processo do monolito compartilha recursos com a aplicação principal - se o volume de eventos crescer muito, pode ser necessário extrair o worker para um processo separado (não um serviço distribuído, apenas um segundo processo rodando o mesmo binário/container em modo worker). Esta extração é simples dado o desacoplamento já existente e não invalida esta decisão.

### Revisão

Esta decisão deve ser revisitada caso:
- Surja um requisito funcional de notificação em tempo real (latência sub-segundo) incompatível com o modelo de polling/notify do outbox.
- O volume de eventos na tabela de outbox cresça a ponto de o worker interno degradar a performance do processo principal, justificando a extração para um processo worker dedicado.

### Decisões relacionadas
- [ADR-001](#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura) - Estilo de decomposição e comunicação da arquitetura
- [ADR-003](#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters) - Arquitetura interna do backend: Hexagonal + Ports & Adapters
- [[ADR-009|Registro de Decisões de Arquitetura 2 ‐ Backend#adr-009---processamento-de-relatórios-e-exportações]] - Processamento de relatórios e exportações (detalhamento do uso do outbox para RF020/RF021)
