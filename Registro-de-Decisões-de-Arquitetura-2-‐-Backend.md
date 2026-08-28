# Registro de Decisões de Arquitetura II ‐ Backend

### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 24/07/2026**

## ADR-005 - Linguagem e framework do backend

### Contexto

A equipe de desenvolvimento é composta por 5 pessoas: um desenvolvedor sênior (responsável por decisões de arquitetura, CI/CD, infraestrutura, integrações e qualidade de processo), dois desenvolvedores backend júnior, um desenvolvedor frontend júnior e um desenvolvedor júnior dedicado a banco de dados. Nesta fase inicial, o sênior estará dividido entre dar suporte direto aos quatro desenvolvedores e avançar em suas próprias frentes.

Este ADR é bloqueante para o ADR-006 (autenticação/autorização), ADR-007 (estratégia de API) e ADR-008 (consistência transacional), e define a stack sobre a qual a dupla de desenvolvedores backend júnior vai trabalhar diretamente no primeiro backlog.

Critérios de decisão relevantes para este contexto específico:
- Aderência natural à arquitetura hexagonal definida no ADR-003 (módulos, injeção de dependência, portas e adaptadores), de forma que a estrutura correta seja o caminho de menor resistência para desenvolvedores júnior, não algo que dependa inteiramente de disciplina manual supervisionada.
- Bom suporte a PostgreSQL e Row-Level Security, sem necessidade de contornos ou bibliotecas de terceiros pouco maduras (ADR-002).
- Ecossistema maduro para as necessidades específicas do domínio: geração de arquivos XLSX/PDF (RF017, RF020, RF021), envio de e-mail transacional (RF001, RF003, RF022), e processamento de jobs em background compatível com o outbox pattern do ADR-004.
- Custo de execução compatível com hospedagem em VPS de baixo custo (restrição confirmada no ADR-001/ADR-002, decisão de provedor ainda pendente no ADR-021).
- Mercado de trabalho amplo no Brasil e disponibilidade de material de estudo em português, dado o perfil júnior da maior parte da equipe de backend.

#### Opções avaliadas

**A - Node.js + TypeScript (NestJS)**

Vantagens: NestJS já é estruturado nativamente em módulos com injeção de dependência, funcionando como um guia estrutural que aproxima a organização do framework da arquitetura hexagonal definida no ADR-003, reduzindo a chance de desvio estrutural por parte de desenvolvedores júnior. TypeScript captura uma classe relevante de erros em tempo de compilação. Ecossistema npm maduro para geração de XLSX (`exceljs`), PDF (`pdf-lib`/`puppeteer`) e envio de e-mail (`nodemailer`). Execução leve e de baixo custo em VPS. Mercado de trabalho JavaScript/TypeScript é o mais amplo no Brasil atualmente, com abundância de material de estudo em português.

Desvantagens: a superfície de decoradores e metaprogramação do NestJS pode ser inicialmente confusa para um desenvolvedor júnior, até a internalização do funcionamento da injeção de dependência.

**B - Python + Django**

Vantagens: o Django Admin gera um painel administrativo com esforço mínimo, atrativo para telas internas de administração (RF025, RF026). ORM maduro, com migrations sólidas.

Desvantagens: Django é opinativo em torno do padrão MVC/MTV tradicional, exigindo mais esforço manual e disciplina para impor a arquitetura hexagonal do ADR-003, já que o framework não guia estruturalmente nessa direção. O Django Admin, principal vantagem da opção, é também um convite a vazar regra de negócio para dentro de views/admin - exatamente o risco que o ADR-003 busca evitar.

**C - Python + FastAPI**

Vantagens: framework leve, adequado para APIs, com tipagem via Pydantic oferecendo benefício de detecção antecipada de erros semelhante ao TypeScript. Boa curva de aprendizado para desenvolvedores com alguma base prévia em Python.

Desvantagens: oferece menos estrutura organizacional pronta que o NestJS - a organização hexagonal precisaria ser inteiramente desenhada pela equipe, sem o framework empurrando na direção correta, o que pesa mais em um time majoritariamente júnior do que em um cenário com desenvolvedores sênior trabalhando sozinhos. Ecossistema de geração de XLSX/PDF é adequado, porém um pouco menos maduro que o do Node para os formatos específicos exigidos.

**D - Java (Spring Boot) ou C## (.NET)**

Vantagens: extremamente maduros para arquitetura em camadas/hexagonal, fortemente tipados, com excelente suporte a PostgreSQL e RLS.

Desvantagens: verbosidade e cerimônia mais altas, com curva de aprendizado mais dura para desenvolvedores júnior e ciclo de feedback (compilação/execução) mais lento no dia a dia. Consumo de memória/CPU em runtime mais alto, pesando na restrição de custo da VPS de baixo custo já assumida. Setup inicial de projeto (build tool, contêiner de injeção de dependência, configuração) tem mais peças móveis para dois desenvolvedores júnior absorverem sem supervisão constante.

### Decisão

Adotar **Node.js com TypeScript, utilizando o framework NestJS**, como stack de backend.

Esta escolha é orientada primariamente pela aderência natural do NestJS à arquitetura hexagonal já definida no ADR-003 - a estrutura de módulos, providers e injeção de dependência do framework mapeia diretamente para o conceito de módulo de domínio, porta e adaptador, servindo como um guia estrutural que reduz a probabilidade de desvio arquitetural por parte da dupla de desenvolvedores backend júnior. Soma-se a isso o ecossistema maduro para os requisitos de geração de arquivos e envio de e-mail transacional, o custo de execução compatível com a restrição de infraestrutura de baixo custo, e a disponibilidade de mercado de trabalho e material de estudo em português, adequados ao perfil atual da equipe.

### Consequências

**Positivas**
- Estrutura de módulos do NestJS funciona como andaime para a arquitetura hexagonal do ADR-003, reduzindo a curva de supervisão necessária do desenvolvedor sênior sobre a dupla júnior de backend.
- TypeScript reduz uma classe relevante de erros antes mesmo da execução, importante em um time com volume alto de código escrito por desenvolvedores júnior.
- Ecossistema maduro cobre diretamente as necessidades de exportação de arquivos (RF017, RF020, RF021) e envio de e-mail transacional (RF001, RF003, RF022), sem necessidade de bibliotecas de terceiros pouco maduras.
- Custo de execução baixo, compatível com a restrição de infraestrutura assumida desde o ADR-001.

**Negativas / trade-offs assumidos**
- A dupla de desenvolvedores backend júnior precisará de um período inicial de acompanhamento mais próximo do sênior para internalizar o funcionamento de decoradores e injeção de dependência do NestJS, antes de ganhar autonomia plena.
- A escolha por Node.js/TypeScript implica que a geração de PDF via `puppeteer` (quando aplicável) tem footprint de memória mais alto que alternativas nativas - ponto a observar ao dimensionar a VPS no ADR-021.

### Revisão

Esta decisão deve ser revisitada caso:
- A curva de aprendizado da dupla júnior com NestJS se mostre, na prática, mais custosa do que o esperado, a ponto de comprometer a velocidade de entrega do primeiro backlog.
- Uma necessidade futura de processamento pesado (ex.: geração de relatório para grande volume histórico) exija uma linguagem com melhor desempenho computacional do que a stack escolhida oferece.

### Decisões relacionadas
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend: Hexagonal + Ports & Adapters
- [ADR-006](#adr-006---modelo-de-autenticação-e-autorização) - Modelo de autenticação/autorização
- [ADR-007](#adr-007---estratégia-de-api) - Estratégia de API
- [ADR-008](#adr-008---consistência-transacional-em-operações-de-estoque) - Consistência transacional em operações de estoque
- ADR-021 - Provedor de nuvem e topologia de hospedagem

## ADR-006 - Modelo de autenticação e autorização

### Contexto

O documento de requisitos já fixa boa parte das regras de autenticação e autorização, restando como decisão arquitetural a forma técnica de implementá-las:

- Hash de senha: bcrypt, fator de custo mínimo 12 (NF011).
- Bloqueio de conta após 5 tentativas de login inválidas, por 15 minutos (RF002).
- Redefinição de senha via link válido por 2 horas, com mensagem genérica caso o e-mail não exista, para não expor cadastros (RF003).
- Autenticação em dois fatores (2FA) via TOTP, opcional para todos os perfis (NF011).
- Timeout de sessão após 60 minutos de inatividade, com aviso 5 minutos antes do encerramento (NF012).
- Controle de acesso baseado em perfil - RBAC - para os perfis Farmacêutico Responsável, Farmacêutico Residente, Gestor/Coordenador e Administrador, cada usuário associado a uma ou mais unidades de saúde (RF001, NF009).

A decisão em aberto é a arquitetura técnica de gerenciamento de sessão: sessão server-side versus token stateless (JWT). Esta decisão se apoia no ADR-005 (NestJS), no ADR-002 (isolamento multi-tenant por `municipio_id`/`unidade_id`) e no ADR-003 (arquitetura hexagonal, isolando o mecanismo de autenticação atrás de uma porta).

Critério relevante herdado dos ADRs anteriores: a volumetria projetada (algumas centenas de requisições simultâneas) não justifica arquiteturas otimizadas para escala horizontal massiva, e a restrição de custo mínimo de infraestrutura favorece soluções sem componentes adicionais (ex.: Redis, ainda não priorizado - ver ADR-019).

#### Opções avaliadas

**A - Sessão server-side (armazenada no PostgreSQL)**

Vantagens: revogação imediata e trivial - bloqueio de conta (RF002), logout (RF004) e expiração por inatividade (NF012) exigem que o acesso seja interrompido de forma imediata, o que uma sessão server-side resolve com uma simples atualização ou remoção de registro, mantendo o servidor como fonte única da verdade. Não introduz infraestrutura nova: uma tabela de sessões no mesmo PostgreSQL já em uso. A volumetria projetada não aproxima o custo de uma consulta adicional por requisição de qualquer limite relevante de desempenho (NF007).

Desvantagens: cada requisição autenticada realiza uma consulta adicional ao banco - irrelevante na escala atual, mas é o trade-off clássico frente a uma solução stateless.

**B - JWT stateless**

Vantagens: validação do token não depende de consulta ao banco de dados, vantagem relevante em cenários de escala horizontal massiva.

Desvantagens: a revogação imediata exigida por RF002 e NF012 obriga, na prática, a manutenção de uma lista de tokens revogados (blacklist) - o que recria estado server-side de forma mais complexa que a opção A, exigindo verificação do token e da blacklist a cada requisição. Para a volumetria projetada deste sistema, o benefício de escala horizontal do JWT não compensa a complexidade adicional introduzida - o mesmo padrão de raciocínio que levou à rejeição de micro-serviços no ADR-001 por desproporção entre complexidade e volumetria real.

### Decisão

Adotar **sessão server-side, armazenada no PostgreSQL**, como mecanismo de gerenciamento de autenticação, com as seguintes definições de design:

1. **Escopo de tenant na sessão**: a sessão carrega `usuario_id`, perfil(is) de acesso e a lista de `municipio_id`/`unidade_id` associados ao usuário. O Guard de autorização do NestJS lê esse escopo diretamente da sessão, sem recalculá-lo a cada requisição, alimentando o controle de acesso definido no ADR-002 (RLS) e no ADR-003 (aplicação do escopo de tenant na camada de aplicação).
2. **2FA (TOTP)**: opt-in por usuário, conforme NF011. O segredo TOTP é armazenado criptografado em repouso, seguindo o mesmo padrão de proteção exigido para dados sensíveis pelo NF010, ainda que não se trate de dado de paciente. Implementação via biblioteca padrão do ecossistema Node (ex.: `otplib`), sem dependência de serviço externo.
3. **Timeout com aviso**: a sessão possui expiração deslizante, renovada a cada requisição, acompanhada de um timestamp de expiração absoluta enviado ao frontend. O frontend utiliza esse timestamp para disparar o aviso 5 minutos antes do encerramento, conforme NF012 - o contrato de dados necessário para essa funcionalidade nasce nesta decisão, ainda que sua exibição seja responsabilidade do módulo de frontend.
4. **Ponto de extensão para autenticação institucional futura**: o mecanismo de autenticação é isolado atrás de uma porta (`AuthProvider`), seguindo a arquitetura hexagonal do ADR-003. O adaptador inicial implementa e-mail/senha local com sessão server-side; a estrutura permite substituição futura por um adaptador de autenticação institucional (ex.: integração gov.br via OAuth2), relevante dado o roadmap comercial B2G identificado no ADR-001, sem exigir reescrita da lógica de autorização/RBAC que consome a sessão.

### Consequências

**Positivas**
- Revogação imediata de acesso (bloqueio, logout, timeout) implementada de forma simples e confiável, sem necessidade de blacklist de tokens.
- Nenhuma infraestrutura adicional além do PostgreSQL já decidido, mantendo o custo de infraestrutura mínimo.
- Isolamento do mecanismo de autenticação atrás de uma porta, preservando a possibilidade de evolução para autenticação institucional (gov.br) sem retrabalho na camada de autorização.

**Negativas / trade-offs assumidos**
- Overhead de uma consulta adicional ao banco por requisição autenticada - aceito dado que a volumetria projetada não aproxima esse custo de qualquer limite relevante de desempenho.
- Caso a base de clientes cresça muito além do cenário projetado, o modelo de sessão server-side pode exigir introdução de um cache (ex.: Redis, já discutido como possibilidade no ADR-019) para reduzir a carga de consultas de sessão sobre o banco principal.

### Revisão

Esta decisão deve ser revisitada caso:
- A volumetria real de requisições autenticadas cresça a ponto de a consulta de sessão a cada requisição se tornar um gargalo de desempenho mensurável.
- Surja um requisito de integração com autenticação institucional (gov.br ou similar) que exija adaptação do `AuthProvider` além do previsto nesta decisão.

### Decisões relacionadas
- [[ADR-002|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy (escopo `municipio_id`/`unidade_id` carregado na sessão)
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (isolamento do mecanismo de autenticação via porta)
- [ADR-005](#adr-005---linguagem-e-framework-do-backend) - Linguagem e framework do backend (NestJS, Guards de autorização)
- ADR-019 - Estratégia de cache (possível evolução futura para cache de sessão)

## ADR-007 - Estratégia de API

### Contexto

O backend foi definido no ADR-005 como Node.js/TypeScript com NestJS, organizado internamente segundo a arquitetura hexagonal do ADR-003. É necessário decidir o estilo de API exposto pelo backend ao frontend (ainda em definição - ADR-011 em aberto) e a estratégia de versionamento.

Fatores relevantes deste contexto:
- Consumidor único e conhecido da API nesta fase: o próprio frontend do FarmaUBS, não uma API pública para terceiros. Não há, no momento, requisito de expor a API para integração externa (a integração com CAF/PEC é manual/por exportação de arquivo, conforme escopo negativo do documento de requisitos).
- Volumetria projetada (centenas de requisições simultâneas) não impõe restrições de desempenho que favoreçam um estilo de API sobre outro.
- Equipe majoritariamente júnior (dois desenvolvedores backend júnior, um frontend júnior), o que favorece um estilo de API amplamente documentado, com curva de aprendizado curta e grande volume de material de estudo disponível.
- Necessidade de contrato de API claro e verificável, dado que o frontend será desenvolvido por um desenvolvedor diferente dos que constroem o backend, sem grande possibilidade de alinhamento informal contínuo.
- O grosso das funcionalidades (RF001–RF028) é composto por operações CRUD e consultas com filtros razoavelmente simples (histórico de dispensas, histórico de inventários, log de auditoria) - não há um caso de uso que demande agregação de dados fortemente heterogênea a ponto de justificar uma linguagem de consulta flexível no cliente.

#### Opções avaliadas

**A - REST (JSON sobre HTTP)**

Vantagens: estilo arquitetural mais difundido e documentado, com o maior volume de material de estudo em português - relevante para o perfil júnior da equipe. Mapeia diretamente para os casos de uso definidos na arquitetura hexagonal do ADR-003 (um recurso/endpoint por caso de uso ou agregado de domínio). NestJS possui suporte de primeira classe para REST, incluindo geração automática de documentação OpenAPI/Swagger via decorators, o que produz um contrato de API verificável sem esforço manual adicional - mitigando o risco de desalinhamento entre backend e frontend desenvolvidos por pessoas diferentes.

Desvantagens: para telas de dashboard que agregam dados de múltiplas fontes (RF018, RF019), pode ser necessário desenhar endpoints agregadores específicos, em vez de uma única consulta flexível.

**B - GraphQL**

Vantagens: permite ao cliente solicitar exatamente os campos necessários, reduzindo sobre-busca de dados; conveniente para telas de dashboard com necessidades variadas de agregação.

Desvantagens: introduz complexidade adicional (resolvers, N+1 de consultas exigindo *dataloaders*, controle de profundidade de consulta) que não tem contrapartida na volumetria ou na complexidade real das consultas deste sistema. Curva de aprendizado adicional para uma equipe majoritariamente júnior, sem benefício claro dado que não há consumidor externo variável da API. Aplicar controle de acesso multi-tenant (ADR-002) e RBAC (ADR-006) de forma consistente é mais complexo em resolvers GraphQL do que em endpoints REST convencionais.

**C - RPC tipado ponta a ponta (ex.: tRPC)**

Vantagens: tipagem compartilhada entre backend e frontend sem geração de contrato intermediário, reduzindo divergência de tipos quando ambas as pontas são TypeScript.

Desvantagens: acopla fortemente a escolha de frontend a TypeScript/JavaScript antes mesmo do ADR-011 ser decidido, retirando flexibilidade de uma decisão que ainda está em aberto. Ecossistema e material de estudo em português significativamente menor que REST, pesando contra o perfil júnior da equipe. Menos adequado caso uma integração externa (ex.: futura API para a CAF) venha a ser necessária, já que RPC tipado ponta a ponta não é um padrão amplamente interoperável como REST.

### Decisão

Adotar **REST (JSON sobre HTTP)** como estilo de API, com as seguintes definições:

- **Versionamento por URI**: todos os endpoints são expostos sob o prefixo `/api/v1/`. Esta é uma medida de baixo custo para preservar a possibilidade de introduzir uma versão futura da API sem quebrar o consumidor atual, sem exigir qualquer mecanismo de versionamento mais sofisticado (ex.: negociação por cabeçalho HTTP) nesta fase.
- **Documentação automática via OpenAPI/Swagger**: geração da documentação da API diretamente a partir dos decorators e DTOs do NestJS (`@nestjs/swagger`), mantendo o contrato de API sempre sincronizado com o código e disponível para consulta pelo desenvolvedor de frontend sem depender de documentação escrita manualmente à parte.
- **Validação de entrada via DTOs**: toda entrada de API é validada por DTOs com `class-validator`/`class-transformer`, idiomático ao NestJS e já alinhado à camada de adaptador de entrada da arquitetura hexagonal (ADR-003) - o DTO valida o formato da requisição antes de chegar ao caso de uso de domínio.
- **Endpoints agregadores para dashboards**: as necessidades de agregação de dados dos indicadores (RF018, RF019) são resolvidas por endpoints REST específicos de leitura (ex.: `/api/v1/indicadores/dashboard`), desenhados para retornar exatamente os dados que a tela correspondente precisa, em vez de expor uma linguagem de consulta genérica ao cliente.

### Consequências

**Positivas**
- Contrato de API claro, documentado automaticamente e verificável, reduzindo o risco de desalinhamento entre o desenvolvedor de frontend e a dupla de backend.
- Baixa curva de aprendizado adicional para a equipe júnior, com abundância de material de referência em português.
- Compatibilidade natural com uma eventual necessidade futura de expor endpoints para integração externa (ex.: uma futura integração direta com a CAF ou o PEC), caso o escopo negativo atual do documento de requisitos venha a mudar.
- Alinhamento direto com a arquitetura hexagonal do ADR-003: um endpoint tende a corresponder a um caso de uso de domínio.

**Negativas / trade-offs assumidos**
- Telas com necessidades de agregação variável podem exigir a criação de múltiplos endpoints especializados ao longo do tempo, em vez de uma única interface de consulta flexível - aceito dado que o volume de telas de dashboard é pequeno e conhecido antecipadamente (RF018, RF019).
- Versionamento por URI é uma solução simples, não a mais elegante a longo prazo - aceito nesta fase por proporcionalidade ao estágio do produto (fase pré-receita, consumidor único e conhecido da API).

### Revisão

Esta decisão deve ser revisitada caso:
- Surja a necessidade de expor a API para múltiplos consumidores externos com necessidades de consulta muito heterogêneas, cenário em que GraphQL passaria a ter uma vantagem real.
- O número de endpoints agregadores de dashboard cresça a ponto de a duplicação de lógica de agregação se tornar um problema de manutenção relevante.

### Decisões relacionadas
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (mapeamento endpoint → caso de uso)
- [ADR-005](#adr-005---linguagem-e-framework-do-backend) - Linguagem e framework do backend (NestJS, suporte nativo a OpenAPI/Swagger)
- [ADR-006](#adr-006---modelo-de-autenticação-e-autorização) - Modelo de autenticação e autorização (aplicação de RBAC por endpoint)
- [[ADR-011|Registro de Decisões de Arquitetura 3 ‐ Frontend#adr-011---framework-de-front-end]] - Framework de frontend (consumidor da API definida aqui)

## ADR-008 - Consistência transacional em operações de estoque

### Contexto

As operações que alteram o estado do estoque - registro de recebimento (RF008), ajuste de entrada (RF009), registro de dispensa (RF010), ajuste de saída (RF011) e inventário mensal (RF013) - precisam garantir consistência mesmo sob acesso concorrente ao mesmo medicamento/lote, e produzir um registro de auditoria imutável, atômico e com estado anterior/posterior (NF018). O RF010 exige ainda que o sistema sugira automaticamente o lote de validade mais próxima (FEFO - First Expired, First Out), o que implica ler e decrementar a quantidade de um lote específico dentro da mesma operação de dispensa.

O nível de concorrência real dentro de uma mesma unidade de saúde foi caracterizado como baixo: tipicamente um único farmacêutico operando por farmácia, com múltiplos farmacêuticos operando simultaneamente apenas em unidades hospitalares, e mesmo nesse caso operando predominantemente sobre medicamentos/lotes distintos na maior parte do tempo. A concorrência real sobre o *mesmo* lote, no *mesmo* instante, é um evento raro.

Este ADR decide o mecanismo de controle de concorrência a ser aplicado nas operações de escrita sobre estoque, dentro do adaptador de repositório definido pela arquitetura hexagonal do ADR-003, sobre o banco PostgreSQL definido no ADR-002/ADR-015.

#### Opções avaliadas

**A - Bloqueio pessimista (row-level lock via `SELECT ... FOR UPDATE`)**

A transação que decrementa ou incrementa a quantidade de um lote adquire um bloqueio de linha no início da operação, impedindo que outra transação concorrente leia esse mesmo lote para escrita até o commit.

Vantagens: modelo mental simples - uma única leitura protegida, seguida de escrita, dentro da mesma transação, sem necessidade de lógica de nova tentativa (retry). Mais fácil de implementar corretamente por desenvolvedores júnior do que um esquema de nova tentativa em caso de conflito. Dado o volume real de concorrência (raríssima disputa pelo mesmo lote), o custo de manter um bloqueio de linha por uma transação curta é desprezível. PostgreSQL implementa bloqueios de linha de forma eficiente nativamente, sem necessidade de biblioteca adicional.

Desvantagens: risco de impasse (*deadlock*) caso uma mesma operação de negócio precise bloquear múltiplos lotes em ordens diferentes (ex.: um ajuste de inventário que afeta vários lotes ao mesmo tempo) - mitigável por uma regra simples de ordenação consistente de bloqueio (ver Decisão). Bloqueios de linha mantidos por mais tempo que o estritamente necessário podem gerar espera desnecessária - mitigável mantendo transações curtas e sem chamadas de rede (e-mail, geração de arquivo) dentro do escopo transacional.

**B - Bloqueio otimista (coluna de versão, verificação no commit, nova tentativa em caso de conflito)**

Cada linha de lote carrega uma coluna de versão. A transação lê o lote e sua versão, calcula a nova quantidade, e só efetiva a escrita se a versão não tiver mudado; em caso de conflito, a operação é reexecutada.

Vantagens: nenhum bloqueio de linha é mantido durante a transação, o que favorece cenários de alta concorrência real sobre o mesmo registro.

Desvantagens: exige lógica de nova tentativa (retry) em toda operação de escrita de estoque - complexidade adicional sem retorno, dado que a concorrência real sobre o mesmo lote é rara. Para desenvolvedores júnior, a lógica de nova tentativa é uma fonte adicional de erro sutil (ex.: reexecutar efeitos colaterais não idempotentes) que o bloqueio pessimista evita por construção.

**C - Confiar apenas no nível de isolamento de transação do banco (ex.: `SERIALIZABLE`), sem controle explícito na aplicação**

Vantagens: nenhuma lógica adicional no código de aplicação; o banco resolve conflitos de serialização automaticamente.

Desvantagens: o nível `SERIALIZABLE` no PostgreSQL pode abortar transações em conflito de forma menos previsível para quem não domina a semântica exata do mecanismo, exigindo de qualquer forma lógica de nova tentativa na aplicação - herdando a mesma desvantagem da opção B, sem o benefício de um modelo mental explícito e visível no código do adaptador de repositório.

### Decisão

Adotar **bloqueio pessimista via `SELECT ... FOR UPDATE`** como mecanismo de controle de concorrência para todas as operações de escrita sobre estoque (RF008, RF009, RF010, RF011, RF013), com as seguintes regras de implementação:

- Toda operação que leia um lote com intenção de alterá-lo (incrementar ou decrementar quantidade) deve fazê-lo dentro de uma transação, com `SELECT ... FOR UPDATE` sobre a linha do lote, no adaptador de repositório correspondente (ADR-003).
- Quando uma única operação de negócio precisar bloquear múltiplos lotes (ex.: um ajuste de inventário afetando vários lotes), os lotes devem ser bloqueados em **ordem consistente e determinística** (ex.: ordenados por identificador de lote crescente), para eliminar o risco de impasse entre transações concorrentes.
- As transações que envolvem bloqueio de linha devem ser mantidas o mais curtas possível, e não devem incluir chamadas a serviços externos (envio de e-mail, geração de arquivo) dentro do mesmo escopo transacional - esses efeitos são disparados de forma assíncrona pelo mecanismo de outbox definido no ADR-004, após o commit da transação principal.
- O registro de auditoria (NF018) é gravado na mesma transação da operação de estoque, garantindo que o estado anterior e posterior fiquem consistentes com a alteração efetivamente commitada.

### Consequências

**Positivas**
- Modelo de implementação simples e direto para a dupla de desenvolvedores backend júnior, sem necessidade de lógica de nova tentativa.
- Corretude garantida por construção para o caso de uso mais crítico do sistema (decremento de estoque com FEFO), com baixo risco de erro sutil.
- Custo de desempenho do bloqueio de linha é desprezível dado o volume real de concorrência caracterizado neste contexto.

**Negativas / trade-offs assumidos**
- Risco de impasse (*deadlock*) em operações que bloqueiam múltiplos lotes, mitigado pela regra de ordenação consistente de bloqueio - esta regra precisa ser seguida disciplinadamente em toda nova operação que bloqueie mais de um lote, e deve ser reforçada em revisão de código.
- Caso a concorrência real sobre o mesmo lote aumente significativamente no futuro (cenário não observado no contexto atual), o bloqueio pessimista pode se tornar um gargalo de desempenho, exigindo reavaliação para um esquema otimista.

### Revisão

Esta decisão deve ser revisitada caso:
- Seja observada, em produção, contenção real e mensurável de bloqueios sobre o mesmo lote, indicando que a concorrência aumentou além do caracterizado neste ADR.
- A regra de ordenação consistente de bloqueio se mostre insuficiente para eliminar impasses em operações que envolvam múltiplos lotes, exigindo um mecanismo mais robusto de prevenção de deadlock.

### Decisões relacionadas
- [[ADR-002|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy (banco PostgreSQL)
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (bloqueio implementado no adaptador de repositório)
- [[ADR-004|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (efeitos assíncronos disparados após commit, fora do escopo transacional do bloqueio)
- [[ADR-015|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-015---sgbd]] - SGBD (PostgreSQL, suporte nativo a `SELECT ... FOR UPDATE`)

## ADR-009 - Processamento de relatórios e exportações

### Contexto

O documento de requisitos define três funcionalidades de exportação de arquivo: exportação do pedido mensal para .xlsx (RF017), relatório de perdas por vencimento em .pdf e .xlsx (RF020), e relatório de inventário mensal em .pdf e .xlsx (RF021), este último com SLA de geração e disponibilização em até 30 segundos para períodos de até 24 meses (NF008).

O ADR-004 já reservou o mecanismo de outbox pattern especificamente para RF020 e RF021, caracterizados como "relatórios pesados", deixando RF017 implicitamente fora desse fluxo assíncrono. Este ADR formaliza esse raciocínio e resolve os pontos que ainda restavam em aberto: o mecanismo de notificação ao frontend sobre a conclusão do relatório, o local de armazenamento do arquivo gerado, e um risco técnico específico introduzido pela escolha de Node.js como runtime do backend (ADR-005).

**Risco técnico relevante**: Node.js executa em uma única thread principal (event loop). Caso a geração de um relatório - em especial a geração de PDF, tipicamente feita via renderização de HTML (ex.: Puppeteer) - seja executada de forma síncrona dentro dessa thread, ela bloqueia o processamento de todas as demais requisições da API durante a geração, não apenas a requisição do usuário que solicitou o relatório. Este é um risco de disponibilidade, distinto da simples percepção de lentidão, e precisa ser endereçado independentemente de a geração do relatório ser síncrona ou assíncrona do ponto de vista do fluxo de negócio.

#### Análise por funcionalidade

**RF017 - Exportação de pedido mensal**: opera sobre um volume de dados pequeno e conhecido (os itens de um único pedido), sem período configurável de histórico. A geração é rápida e não compete de forma relevante com outras requisições da API. Tratar este caso pelo fluxo assíncrono do outbox introduziria complexidade (identificador de job, polling) sem ganho real, contrariando o princípio de proporcionalidade já aplicado em decisões anteriores (ADR-001, ADR-004).

**RF020 e RF021 - Relatórios de perdas e de inventário**: operam sobre período configurável e, com o crescimento do histórico já antecipado no ADR-017, podem envolver volume de dados significativamente maior - os "relatórios pesados" já identificados como candidatos ao outbox pattern desde o ADR-004.

#### Opções avaliadas para o mecanismo de geração de RF020/RF021

**A - Outbox (ADR-004), com geração do arquivo ainda na thread principal do processo**

Vantagens: reaproveita o worker do outbox já decidido, sem infraestrutura nova.

Desvantagens: não resolve o risco de bloqueio do event loop - o worker roda no mesmo container/processo (ADR-023), de modo que, mesmo sendo assíncrono do ponto de vista do fluxo de negócio, a geração do arquivo ainda bloquearia a mesma thread que atende as demais requisições da API.

**B - Outbox (ADR-004), com geração do arquivo executada em `worker_threads` nativo do Node.js, dentro do mesmo container**

Vantagens: resolve o risco de bloqueio do event loop sem exigir processo ou container adicional - a thread de trabalho (`worker_thread`) executa em paralelo real à thread principal. Permanece coerente com a decisão do ADR-023 de manter o worker do outbox no mesmo container da API. Recurso nativo e maduro do ecossistema Node.js, disponível desde versões antigas do runtime, sem dependência de biblioteca externa para a paralelização em si.

Desvantagens: exige código adicional de coordenação (transferência de dados de entrada para a thread de trabalho e recebimento do resultado) em comparação a uma geração direta - custo pequeno e proporcional ao risco mitigado.

**C - Processo ou container dedicado à geração de relatórios**

Vantagens: isolamento completo de recursos para a geração de relatórios, sem risco de disputar CPU com a API principal.

Desvantagens: antecipa exatamente a extração que os ADR-004 e ADR-023 já registraram como gatilho de revisão futura, não como decisão necessária no estágio atual - desproporcional ao volume real de relatórios gerados por dia nesta fase do produto (poucas UBSs parceiras).

### Decisão

1. **RF017 (exportação de pedido)**: processado de forma **síncrona**, dentro do ciclo request-response normal da API, sem passar pelo mecanismo de outbox.
2. **RF020 e RF021 (relatórios de perdas e inventário)**: processados de forma **assíncrona via outbox pattern** (ADR-004), com a geração do arquivo - em especial a geração de PDF - executada em **`worker_threads`**, de modo a não bloquear a thread principal do processo Node.js que atende as demais requisições da API.
3. **Notificação ao frontend sobre a conclusão do relatório**: via **polling simples**, seguindo o estilo REST já definido no ADR-007 (ex.: `GET /api/v1/relatorios/:jobId/status`). Não é adotado WebSocket ou Server-Sent Events, dado que não há requisito de notificação em tempo real e o SLA de até 30 segundos do NF008 é plenamente compatível com polling em intervalos curtos.
4. **Armazenamento do arquivo gerado**: em disco local da VPS definida no ADR-021, em um caminho de diretório isolado por `municipio_id`/`unidade_id`. O download do arquivo exige a mesma autenticação e autorização (RBAC, ADR-006) de qualquer outro endpoint da API - nunca um link estático de acesso público.
5. **Política de expurgo de arquivos gerados**: arquivos de relatório gerados há mais de 48 horas são removidos automaticamente do disco local, evitando acúmulo indefinido de espaço em disco na VPS de custo mínimo.

### Consequências

**Positivas**
- Proporcionalidade entre complexidade de implementação e volume real de dados de cada funcionalidade - RF017 permanece simples, RF020/RF021 recebem o tratamento assíncrono que seu volume potencial justifica.
- Risco de bloqueio do event loop por geração de PDF mitigado sem necessidade de infraestrutura adicional, preservando a decisão de manter o worker do outbox no mesmo container (ADR-023).
- Mecanismo de notificação (polling) simples, coerente com o estilo REST já adotado, sem introduzir tecnologia de comunicação em tempo real desnecessária.
- Custo de armazenamento em disco controlado por política de expurgo automática.

**Negativas / trade-offs assumidos**
- Uso de `worker_threads` introduz código de coordenação adicional que a equipe backend júnior precisa compreender, ainda que de escopo limitado a esta funcionalidade específica.
- Armazenamento em disco local da VPS (não em armazenamento externo dedicado) significa que a disponibilidade dos arquivos de relatório está atrelada à disponibilidade da própria VPS - consistente com a topologia de hospedagem já aceita no ADR-021, sem agravá-la.
- Polling do frontend gera requisições periódicas adicionais à API enquanto um relatório está em processamento - volume desprezível dado o baixo número de relatórios gerados simultaneamente nesta fase.

### Revisão

Esta decisão deve ser revisitada caso:
- O volume ou a frequência de geração de relatórios cresça a ponto de `worker_threads` não ser suficiente para isolar adequadamente o impacto no event loop principal, justificando a extração para um processo ou container dedicado (opção C).
- Surja um requisito de notificação em tempo real sobre a conclusão de relatórios, que o polling não atenda de forma satisfatória.
- O volume de arquivos gerados exija uma política de expurgo mais sofisticada ou armazenamento externo dedicado, em vez de disco local da VPS.

### Decisões relacionadas
- [[ADR-004|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (outbox pattern, origem da distinção síncrono/assíncrono)
- [ADR-005](#adr-005---linguagem-e-framework-do-backend) - Linguagem e framework do backend (Node.js, origem do risco de bloqueio do event loop)
- [ADR-006](#adr-006---modelo-de-autenticação-e-autorização) - Modelo de autenticação e autorização (aplicado ao download de relatórios)
- [ADR-007](#adr-007---estratégia-de-api) - Estratégia de API (padrão REST para o endpoint de status de geração)
- [[ADR-017|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-017---estratégia-de-particionamento-de-histórico]] - Estratégia de particionamento de histórico (crescimento de volume que caracteriza RF020/RF021 como "pesados")
- ADR-021 - Provedor de nuvem e topologia de hospedagem (armazenamento em disco local da VPS)
- ADR-023 - Containerização e orquestração (worker do outbox no mesmo container)


## ADR-010 - Motor de previsão de demanda

### Contexto

O RF015 exige que o sistema calcule e exiba uma sugestão de quantidade a pedir para cada medicamento, com base em: consumo médio histórico (mínimo 3 meses, preferencialmente 12 meses para capturar sazonalidade), estoque atual, tempo médio de entrega da CAF (configurável por unidade de saúde, conforme RF026/RF027), aplicando ponto de pedido e estoque de segurança.

Trata-se da funcionalidade mais algorítmica do sistema - não uma operação CRUD, mas um cálculo sobre série histórica de consumo. O requisito, tal como escrito, corresponde a uma fórmula de gestão de estoque bem estabelecida (ponto de reposição = consumo médio diário × tempo de entrega + estoque de segurança), não a um modelo estatístico ou preditivo sofisticado.

Este ADR decide a abordagem de implementação desse motor de cálculo, considerando: a natureza determinística do que o RF015 efetivamente exige; a necessidade de auditabilidade e explicabilidade da sugestão gerada, relevante em um contexto de gestão de abastecimento de saúde pública onde decisões podem ser questionadas; o volume limitado de dados históricos disponível durante a fase de piloto (poucos meses de operação real); e a arquitetura hexagonal já definida no ADR-003, que favorece a formalização de regras de negócio relevantes como casos de uso explícitos.

#### Opções avaliadas

**A - Regra determinística simples, implementada como caso de uso explícito dentro do módulo de pedidos**

Vantagens: corresponde exatamente ao que o RF015 exige - uma fórmula com parâmetros configuráveis por unidade de saúde (limiar de alerta, estoque de segurança, tempo de entrega, já previstos em RF026/RF027), sem elementos probabilísticos ou adaptativos não solicitados pelo requisito. Testável unitariamente de forma direta (ADR-030), com entrada e saída determinísticas, sem necessidade de dataset de treino ou validação estatística. Não introduz infraestrutura nova, residindo inteiramente dentro do monolito modular já decidido (ADR-001), como qualquer outro caso de uso do domínio. Auditável e explicável para o farmacêutico - a origem de uma sugestão de quantidade é rastreável a uma fórmula determinística, característica valiosa em um contexto de gestão pública de abastecimento de medicamentos.

Desvantagens: não captura sazonalidade de forma sofisticada além de médias móveis simples sobre a janela configurável de 3 a 12 meses - mas esta limitação é consistente com o que o próprio documento de requisitos pede, que menciona apenas "capturar sazonalidade" via essa janela, não um modelo preditivo.

**B - Serviço ou módulo estatístico mais sofisticado (médias móveis ponderadas, suavização exponencial, ou modelo de série temporal)**

Vantagens: potencial de maior precisão de previsão à medida que mais dados históricos de qualidade estejam disponíveis.

Desvantagens: nenhum requisito funcional do documento original exige esse nível de sofisticação nesta fase - introduzi-lo agora seria resolver um problema não colocado na mesa, o mesmo risco de over-engineering já evitado em outras decisões (ADR-001, ADR-004). Reduz a explicabilidade da sugestão gerada, diminuindo a auditabilidade valiosa neste contexto. Exige volume e qualidade de dados históricos superiores ao que a fase de piloto, com poucos meses de operação real, tende a oferecer - a ferramenta certa, porém no momento errado do produto.

**C - Serviço externo ou extraível desde já (ex.: microsserviço dedicado de previsão)**

Vantagens: isolamento de responsabilidade e possibilidade de escalar o motor de previsão de forma independente.

Desvantagens: contradiz diretamente o ADR-001, que estabeleceu o monolito modular sem justificativa de volumetria para extração de qualquer módulo nesta fase. Não há razão técnica atual para isolar este cálculo como serviço separado.

### Decisão

Adotar **regra determinística simples** (ponto de pedido e estoque de segurança, com médias móveis sobre a janela configurável de 3 a 12 meses definida pelo RF015), implementada como um **caso de uso explícito** dentro do módulo de pedidos, seguindo a arquitetura hexagonal do ADR-003 - por se tratar da regra de negócio de maior complexidade do domínio, é um candidato natural à formalização como caso de uso nomeado (ex.: `CalcularSugestaoDePedido`), em vez de uma passagem direta e simplificada como seria aceitável para funcionalidades puramente CRUD. Esta formalização também facilita o cumprimento do teste unitário obrigatório definido no ADR-030 para todo caso de uso novo do domínio.

### Consequências

**Positivas**
- Implementação proporcional ao que o RF015 efetivamente exige, sem sofisticação não solicitada.
- Sugestão de pedido auditável e explicável ao farmacêutico, relevante em um contexto de gestão pública de abastecimento.
- Testabilidade unitária direta, sem dependência de infraestrutura de dados adicional.
- Nenhuma infraestrutura nova introduzida, mantendo a proporcionalidade já estabelecida desde o ADR-001.

**Negativas / trade-offs assumidos**
- A precisão da sugestão gerada é limitada pela simplicidade do modelo de médias móveis - aceito conscientemente nesta fase, dado o volume de dados históricos disponível e a ausência de exigência de maior sofisticação no documento de requisitos original.

### Revisão

Esta decisão deve ser revisitada, com prioridade a ser avaliada a qualquer momento em que houver dados suficientes para justificá-la, caso surja qualquer uma das seguintes condições:

- Volume histórico de consumo suficiente (idealmente múltiplos ciclos anuais completos) tenha sido acumulado por uma base relevante de UBSs, permitindo avaliar com dados reais se um modelo mais sofisticado produziria ganho de precisão mensurável.
- Farmacêuticos usuários do sistema relatem, de forma recorrente, sugestões de pedido percebidas como imprecisas em cenários de sazonalidade real (ex.: surtos sazonais de dengue ou de doenças respiratórias) não capturados adequadamente pela média móvel simples.
- O roadmap comercial de expansão para múltiplos municípios (ADR-001) atinja uma escala de dados agregados que torne viável e valiosa a aplicação de um algoritmo probabilístico mais sofisticado - médias móveis ponderadas, suavização exponencial, ou um modelo de série temporal propriamente dito - como evolução do motor de previsão de demanda.

Este gatilho permanece deliberadamente aberto e deve ser reavaliado periodicamente pelo time de arquitetura, não apenas mediante ocorrência de um evento específico único.

### Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (monolito modular, ausência de justificativa para extração de serviço)
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (caso de uso explícito para regra de negócio relevante)
- [[ADR-017|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-017---estratégia-de-particionamento-de-histórico]] - Estratégia de particionamento de histórico (crescimento do volume de dados históricos relevante para a revisão futura)
- ADR-030 - Estratégia de testes (teste unitário obrigatório para o caso de uso deste motor de cálculo)

