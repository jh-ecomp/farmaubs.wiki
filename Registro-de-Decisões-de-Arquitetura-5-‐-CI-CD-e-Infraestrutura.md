### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 24/07/2026**

# ADR-020 - Estratégia de backup e disaster recovery

# ADR-021 - Provedor de nuvem e topologia de hospedagem

## Contexto

A infraestrutura de hospedagem do FarmaUBS precisa ser definida em um contexto de custo mínimo (fase pré-receita, sem contrato institucional hoje, conforme Q6 registrada na fase de levantamento de requisitos arquiteturais), com a restrição adicional de que a arquitetura de software deve permanecer portável em relação ao provedor escolhido, para que a decisão de infraestrutura tomada sob restrição orçamentária temporária não se converta em um lock-in permanente.

Decisões anteriores restringem o espaço de opções:
- O monolito modular (ADR-001) exige um único ambiente de execução de aplicação, não orquestração multi-serviço.
- PostgreSQL com Row-Level Security (ADR-015, ADR-016) exige controle pleno sobre configuração do banco - nem todo serviço de banco gerenciado expõe RLS ou parâmetros avançados de servidor sem restrição.
- O monorepo (ADR-022) produz dois artefatos deployáveis a partir de um único build: a API NestJS e os arquivos estáticos do frontend React/Vite.

### Opções avaliadas

**A - VPS genérica (ex.: Hetzner, DigitalOcean, Contabo) com Docker Compose auto-gerenciado**

Vantagens: opção de menor custo entre as avaliadas para a carga projetada (algumas centenas de requisições simultâneas). Controle pleno sobre a configuração do PostgreSQL, sem depender do que um serviço gerenciado específico expõe ou restringe. Portabilidade máxima - a infraestrutura é composta apenas por containers Docker rodando em uma máquina Linux genérica, sem dependência de recurso proprietário de provedor; migrar de provedor no futuro equivale a trocar de servidor, não a reescrever infraestrutura.

Desvantagens: exige que o desenvolvedor sênior assuma responsabilidade operacional manual - atualização de sistema operacional, backup, monitoramento básico e hardening de segurança inicial. Nenhuma redundância ou alta disponibilidade embutida - uma falha da VPS interrompe o serviço até recuperação manual, reforçando a importância futura do ADR-020 (backup e disaster recovery, ainda não priorizado, mas cujo risco já existe desde a operação inicial).

**B - PaaS com camada gratuita (ex.: Railway, Render, Fly.io)**

Vantagens: deploy simplificado, sem gerenciamento manual de sistema operacional; muitos oferecem PostgreSQL gerenciado integrado.

Desvantagens: camadas gratuitas tipicamente apresentam comportamento de "sleep"/cold-start após período de inatividade, limite de horas mensais de execução, ou expiração após período promocional - comportamento inadequado a um sistema de uso diário real por farmacêuticos em unidades de saúde, mesmo em fase de piloto. A transição para o plano pago desses provedores tende a ter custo por unidade de recurso superior ao de uma VPS equivalente, tornando a economia inicial temporária. Os serviços de PostgreSQL gerenciado desses provedores por vezes restringem extensões e parâmetros avançados de configuração, criando risco de atrito com o desenho de RLS e particionamento já definido nos ADR-016 e ADR-017.

**C - Hyperscaler com camada gratuita (AWS, GCP, Azure)**

Vantagens: camada gratuita cobre uma carga pequena por período limitado (12 meses na AWS) ou com limites permanentes reduzidos (GCP).

Desvantagens: após a camada gratuita, comprovadamente a opção de maior custo entre as avaliadas para a escala de carga projetada - hyperscalers são otimizados para arquiteturas com múltiplos serviços gerenciados, não para um monolito único com um banco PostgreSQL. Complexidade de configuração (gerenciamento de identidade e acesso, redes virtuais, grupos de segurança) desproporcional à escala-alvo já definida no ADR-001, com risco real de consumir tempo do desenvolvedor sênior em configuração de infraestrutura em detrimento do suporte à equipe de desenvolvimento, prioridade definida para este momento do projeto. Apresenta, na prática, maior risco de lock-in que as demais opções caso serviços proprietários (ex.: extensões específicas de banco gerenciado, papéis de IAM entrelaçados) sejam adotados sem cuidado extremo - contrariando diretamente o princípio de portabilidade estabelecido para esta decisão.

**D - Serviço de PostgreSQL gerenciado dedicado (ex.: Neon, Supabase) combinado com VPS/PaaS simples para a aplicação**

Vantagens: combina banco gerenciado com backup automático (adiantando parte do futuro ADR-020) com hospedagem simples da aplicação em uma VPS de baixo custo. Serviços como Neon e Supabase suportam RLS nativamente, por serem PostgreSQL genuíno, não uma abstração proprietária.

Desvantagens: divide a infraestrutura entre dois provedores distintos, adicionando uma peça de configuração e gestão de conta/fatura adicional, ainda que cada componente seja simples isoladamente. Camadas gratuitas desses serviços também apresentam limites (armazenamento, pausa de projeto por inatividade em determinados planos), sujeitas ao mesmo risco identificado na opção B, a depender do plano específico.

## Decisão

Adotar **VPS genérica com Docker Compose auto-gerenciado** (opção A) como topologia de hospedagem do FarmaUBS nesta fase.

Esta escolha é orientada principalmente pelo princípio de portabilidade estabelecido desde a fase de levantamento de requisitos arquiteturais: a infraestrutura de hoje deve ser a mais barata disponível, sem que essa restrição temporária de orçamento se converta em acoplamento permanente da arquitetura de software a um provedor específico. Entre as opções avaliadas, apenas a VPS genérica com Docker oferece portabilidade real e não apenas nominal - não há recurso proprietário de provedor entre o código da aplicação e a máquina de execução, tornando a migração futura para outro provedor uma troca de servidor, não uma reescrita de infraestrutura.

O custo operacional assumido (backup, monitoramento básico, hardening inicial) é reconhecido como trabalho manual de responsabilidade do desenvolvedor sênior, mas de natureza majoritariamente pontual (configuração inicial), distinto do suporte contínuo à equipe de desenvolvimento que é a prioridade definida para este momento do projeto.

**A escolha do provedor de VPS específico permanece deliberadamente em aberto**, a ser decidida pelo desenvolvedor sênior após avaliação comparativa de planos disponíveis no momento da contratação, incluindo considerações de custo, localização de data center e eventuais exigências futuras de hospedagem em território nacional decorrentes de contratos públicos.

## Consequências

**Positivas**
- Menor custo de infraestrutura entre as opções avaliadas para a carga atual, compatível com a fase pré-receita do produto.
- Portabilidade real da arquitetura de software em relação ao provedor de hospedagem, preservando a possibilidade de migração futura sem reescrita de infraestrutura.
- Controle pleno sobre a configuração do PostgreSQL, sem restrição de recursos avançados por parte de um serviço gerenciado.

**Negativas / trade-offs assumidos**
- Responsabilidade operacional manual (atualização de sistema operacional, backup, monitoramento, hardening) recai sobre o desenvolvedor sênior, sem a rede de segurança operacional que um serviço gerenciado ofereceria.
- Ausência de redundância/alta disponibilidade embutida - uma falha da VPS interrompe o serviço até recuperação manual, reforçando a prioridade de, no futuro próximo, tratar formalmente o ADR-020 (backup e disaster recovery).
- A escolha do provedor específico e sua configuração inicial (backup, monitoramento) ainda precisam ser executadas antes de qualquer deploy de produção - este ADR resolve a topologia, não a execução.

## Revisão

Esta decisão deve ser revisitada caso:
- A base de clientes cresça a ponto de a responsabilidade operacional manual sobre uma VPS única se tornar um gargalo real para o desenvolvedor sênior, justificando a migração para um serviço gerenciado ou a introdução de redundância.
- Um contrato público futuro exija formalmente hospedagem em território nacional ou certificação específica de provedor de nuvem, o que influenciaria diretamente a escolha do provedor de VPS específico, ainda em aberto.

## Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (monolito modular, escala-alvo)
- [[ADR-015|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-015---sgbd]] - SGBD (PostgreSQL, controle de configuração necessário)
- [[ADR-016|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-016---modelagem-multi-tenant-no-banco]] - Modelagem multi-tenant no banco (RLS, dependente de configuração plena do banco)
- [ADR-020](#adr-020---estratégia-de-backup-e-disaster-recovery) - Estratégia de backup e disaster recovery (ainda não priorizado, risco já presente desde esta decisão)
- [ADR-022](#adr-022---organização-de-repositórios) - Organização de repositórios (monorepo, dois artefatos deployáveis)
- [ADR-023](#adr-023---containerização-e-orquestração) - Containerização e orquestração (detalhamento do uso de Docker sobre esta topologia)

# ADR-022 - Organização de repositórios

## Contexto

Com backend (ADR-005, NestJS), frontend (ADR-011, React) e banco de dados (ADR-002, ADR-003) já decididos, é necessário definir como o código é organizado em repositório(s) antes do início do desenvolvimento - decisão anterior e independente da containerização (ADR de infraestrutura correspondente) e do pipeline de CI/CD, ambos dependentes desta.

Ponto de partida relevante: pela arquitetura hexagonal definida no ADR-003 e pela estratégia de multi-tenancy do ADR-002, o schema, as migrations e as políticas de Row-Level Security do banco de dados são parte do adaptador de repositório do backend, não um artefato com ciclo de vida ou deploy independente. Um repositório de banco de dados separado só faria sentido em um cenário de múltiplos serviços com deploys independentes compartilhando um banco - cenário de micro-serviços já descartado no ADR-001. O desenvolvedor de banco de dados, portanto, atua dentro do repositório do backend, não em um projeto à parte. A decisão real em aberto é: **backend e frontend em repositórios separados (poliato) ou em um único repositório (monorepo)**.

Fatores relevantes:
- Backend e frontend são ambos escritos em TypeScript (ADR-005, ADR-011), criando uma oportunidade real de compartilhamento de tipos (ex.: formas de DTOs de resposta da API definida no ADR-007) entre as duas pontas.
- Equipe pequena (5 pessoas) trabalhando no mesmo produto, sem necessidade organizacional de fronteiras de acesso ou de deploy independente entre times distintos.
- Perfil predominantemente júnior da equipe, favorecendo menor carga cognitiva de navegação entre repositórios para entender uma funcionalidade de ponta a ponta.
- Muitas mudanças nesta fase inicial do produto tendem a afetar simultaneamente o contrato de API e seu consumo no frontend - um cenário comum de evolução conjunta.

### Opções avaliadas

**A - Poliato (um repositório por aplicação: backend, frontend)**

Vantagens: fronteira de deploy limpa e ciclo de CI independente por padrão; modelo mental simples de uma responsabilidade por repositório.

Desvantagens: qualquer tipo compartilhado entre backend e frontend precisa ser publicado como pacote npm à parte ou duplicado manualmente em cada lado, criando risco de divergência de contrato que o OpenAPI/Swagger do ADR-007 mitiga, mas não elimina. Uma mudança que afeta contrato de API e consumo no frontend simultaneamente exige duas branches e dois PRs coordenados manualmente - atrito real para um time pequeno em fase de validação de produto. Aumenta a carga cognitiva de onboarding para desenvolvedores júnior, que precisam navegar múltiplos repositórios para entender uma funcionalidade de ponta a ponta.

**B - Monorepo (um único repositório, com backend e frontend como workspaces)**

Vantagens: um único clone e uma única fonte de verdade, reduzindo fricção de onboarding e uso diário para a equipe júnior. Permite compartilhamento real de tipos TypeScript entre backend e frontend (ex.: um pacote interno de tipos/DTOs), reduzindo divergência de contrato além do que o Swagger já cobre. Uma mudança que afeta API e consumo do frontend simultaneamente cabe em um único pull request, revisável de uma vez. Um único pipeline de CI pode ser configurado com filtro por pasta alterada, evitando execução desnecessária de testes de uma aplicação quando apenas a outra foi modificada.

Desvantagens: exige uma ferramenta de gerenciamento de workspace (ex.: pnpm workspaces, possivelmente combinada com Turborepo ou Nx), configuração inicial adicional ainda que pequena. Sem disciplina de configuração de CI por pasta alterada, o pipeline pode ficar mais lento por executar testes de ambas as aplicações a cada mudança - mitigável, mas exige atenção desde o início.

## Decisão

Adotar **monorepo**, com gerenciamento de workspaces via **pnpm workspaces**, organizado da seguinte forma:

```
/apps/backend     → NestJS (inclui migrations e schema do banco de dados)
/apps/frontend    → React + Vite
/packages/shared  → tipos e DTOs compartilhados entre backend e frontend
/infra            → docker-compose de desenvolvimento local, manifests de deploy
```

O desenvolvedor de banco de dados atua dentro de `/apps/backend`, consistente com a decisão de que o banco de dados é parte do adaptador de repositório do backend (ADR-003), não um artefato de repositório próprio.

O motivo principal da decisão não é preferência estilística: backend e frontend sendo ambos TypeScript cria uma oportunidade concreta de compartilhamento de contrato de tipos que um poliato desperdiçaria, e o tamanho e perfil da equipe atual não apresentam nenhuma necessidade genuína de isolamento entre repositórios que compense essa perda.

## Consequências

**Positivas**
- Onboarding mais simples para a equipe júnior - um único clone, uma única fonte de verdade.
- Compartilhamento de tipos entre backend e frontend reduz risco de divergência de contrato de API além do que o Swagger do ADR-007 já cobre.
- Mudanças que afetam simultaneamente API e frontend ficam contidas em um único pull request.
- Base organizacional pronta para o ADR de containerização e para o pipeline de CI/CD, ambos dependentes desta estrutura de pastas.

**Negativas / trade-offs assumidos**
- Necessidade de configurar corretamente a ferramenta de workspace (pnpm) e, eventualmente, um orquestrador de tarefas com cache (Turborepo/Nx) para evitar que o pipeline de CI execute testes desnecessários a cada mudança - responsabilidade do desenvolvedor sênior configurar isso corretamente desde o início do repositório.
- Todo o histórico de commits do produto fica concentrado em um único repositório - sem impacto prático negativo identificado para este contexto, mas registrado como característica da escolha.

## Revisão

Esta decisão deve ser revisitada caso:
- A equipe cresça a ponto de backend e frontend passarem a ser mantidos por times genuinamente distintos, com necessidade de fronteiras de acesso ou de deploy independentes entre eles.
- O monorepo cresça a um tamanho que exija ferramental de escala (ex.: build cacheado distribuído) muito além do que pnpm workspaces oferece nativamente - cenário a ser resolvido primeiro com um orquestrador de tarefas como Turborepo/Nx antes de considerar a separação em múltiplos repositórios.

## Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (monolito modular, ausência de necessidade de deploy independente)
- [[ADR-002|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] - Estratégia de multi-tenancy / ADR-003 - Arquitetura interna do backend (banco de dados como parte do backend, sem repositório próprio)
- [[ADR-005|Registro de Decisões de Arquitetura 2 ‐ Backend#adr-005---linguagem-e-framework-do-backend]] - Linguagem e framework do backend / ADR-011 - Framework de frontend (ambos TypeScript, base do compartilhamento de tipos)
- [[ADR-007|Registro de Decisões de Arquitetura 2 ‐ Backend#adr-007---estratégia-de-api]] - Estratégia de API (contrato compartilhado via pacote `shared`)

# ADR-023 - Containerização e orquestração

## Contexto

O ADR-021 já estabeleceu Docker como tecnologia de container e VPS única como topologia de hospedagem, como parte da justificativa de portabilidade da infraestrutura. O ADR-022 definiu a organização em monorepo, com backend (API NestJS) e frontend (estáticos React/Vite) como os dois artefatos deployáveis a partir do mesmo repositório.

Este ADR formaliza duas decisões que ainda restavam em aberto: **(1)** se algum orquestrador de containers é necessário além do próprio Docker, e **(2)** a estrutura de composição que serve tanto ao ambiente de desenvolvimento local da equipe quanto à produção - resolvendo, junto com esta decisão, a necessidade prática de que os quatro desenvolvedores consigam subir o ambiente completo localmente desde o primeiro dia, sem depender de suporte manual do desenvolvedor sênior a cada novo onboarding.

### Opções avaliadas para orquestração

**A - Docker Compose puro, sem orquestrador**

Vantagens: overhead operacional mínimo - um arquivo de composição e um comando para subir todo o ambiente. Coerente com a topologia de VPS única já decidida no ADR-021: orquestradores como Kubernetes ou Swarm existem para coordenar múltiplos nós, inexistentes neste cenário. Curva de aprendizado baixa para a equipe júnior, que já utilizará Compose no ambiente de desenvolvimento local, tornando o modelo mental de produção uma extensão direta do que já é familiar do dia a dia.

Desvantagens: sem auto-healing sofisticado ou rolling update automático - reinício de container em caso de falha é manual ou via script simples, não um recurso nativo do orquestrador.

**B - Docker Swarm**

Vantagens: orquestração real (rolling update, healthcheck com reinício automático), com curva de aprendizado mais baixa que Kubernetes e reaproveitamento quase direto da sintaxe do Compose.

Desvantagens: overhead ainda desproporcional para um nó único - o benefício do Swarm se realiza coordenando múltiplos nós, fora do horizonte de planejamento atual. Comunidade e ferramental ao redor do Swarm encolheram nos últimos anos frente a Kubernetes, reduzindo o suporte disponível em caso de dificuldade.

**C - Kubernetes (ou variante como K3s)**

Vantagens: orquestração completa e madura para ambientes distribuídos de múltiplos nós.

Desvantagens: overhead operacional e de aprendizado claramente desproporcional ao estágio do produto e à restrição de custo mínimo - o mesmo raciocínio que já levou à rejeição de micro-serviços no ADR-001 se aplica com ainda mais força aqui, pois Kubernetes sem múltiplos serviços a orquestrar não entrega o benefício que justificaria sua complexidade. Descartada sem ressalvas nesta fase.

## Decisão

Adotar **Docker Compose puro**, sem orquestrador adicional, com a seguinte estrutura de arquivos de composição:

- `docker-compose.yml` - configuração base, comum a todos os ambientes.
- `docker-compose.dev.yml` - overrides de desenvolvimento local: hot-reload, portas expostas para acesso direto, volumes montados a partir do código-fonte local.
- `docker-compose.prod.yml` - overrides de produção: variáveis de ambiente de produção, ausência de bind mount de código-fonte, política de reinício automático de container.

**Serviços definidos no Compose**:
- `postgres` - banco de dados definido no ADR-015.
- `api` - aplicação NestJS (backend), incluindo o worker do outbox pattern (ADR-004) executando como **processo interno ao mesmo container**, não como serviço separado. Esta escolha prioriza simplicidade operacional nesta fase, dado o volume atual de eventos assíncronos, mas é registrada como gatilho de revisão explícito (ver seção "Revisão"), coerente com a evolução futura já prevista no próprio ADR-004.
- `frontend` - em desenvolvimento, servidor de desenvolvimento do Vite; em produção, build estático servido por um Nginx simples.

**Registro de imagem**: nesta fase, sem uso de um registry de imagens externo (ex.: Docker Hub privado, GitHub Container Registry) - o build das imagens ocorre diretamente na VPS a partir do repositório, dado que existe apenas um ambiente de produção. Esta escolha é registrada como gatilho de revisão explícito, a ser reavaliada quando o pipeline de CI/CD (ADR-024, ainda não priorizado) ou múltiplos ambientes/VPS entrarem em operação.

Esta estrutura resolve, junto com a decisão de orquestração, a necessidade de setup de desenvolvimento local: os quatro desenvolvedores sobem o ambiente completo (Postgres, API e frontend) com um único comando (`docker compose -f docker-compose.yml -f docker-compose.dev.yml up`), sem depender de configuração manual assistida pelo desenvolvedor sênior a cada onboarding.

## Consequências

**Positivas**
- Overhead operacional mínimo, coerente com a topologia de VPS única e com a restrição de custo mínimo já estabelecidas no ADR-021.
- Modelo mental único de containerização compartilhado entre desenvolvimento local e produção, reduzindo a curva de aprendizado para a equipe júnior.
- Ambiente de desenvolvimento local reprodutível e de configuração simples, resolvendo diretamente a necessidade prática de onboarding autônomo da equipe.

**Negativas / trade-offs assumidos**
- Ausência de auto-healing e rolling update automático - falhas de container exigem intervenção manual ou script simples de reinício, responsabilidade operacional que recai sobre o desenvolvedor sênior, na mesma linha já assumida no ADR-021.
- O worker do outbox pattern rodando no mesmo container da API compartilha recursos com a aplicação principal - se o volume de eventos crescer significativamente, a extração para um processo/container dedicado (já prevista como possibilidade no ADR-004) precisará ser executada.
- Build de imagem diretamente na VPS, sem registry externo, significa que não há histórico versionado de imagens de build para rollback rápido - mitigável no curto prazo pelo controle de versão do próprio código-fonte no monorepo (ADR-022), mas é uma limitação real a ser resolvida quando o CI/CD for tratado formalmente.

## Revisão

Esta decisão deve ser revisitada caso:
- O volume de eventos processados pelo worker do outbox cresça a ponto de justificar sua extração para um container/processo separado, conforme já sinalizado como possibilidade no ADR-004.
- O pipeline de CI/CD (ADR-024) ou a introdução de múltiplos ambientes/VPS (ADR-025) tornem necessário o uso de um registry de imagens externo, em vez de build direto na VPS.
- A ausência de auto-healing se mostre, na prática, um problema operacional recorrente, justificando a adoção de Docker Swarm.

## Decisões relacionadas
- [[ADR-001|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-001---estilo-de-decomposição-e-comunicação-da-arquitetura]] - Estilo de decomposição e comunicação (monolito modular, escala-alvo que dispensa orquestração multi-nó)
- [[ADR-004|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (worker do outbox, ponto de extensão futuro já previsto)
- [ADR-021](#adr-021---provedor-de-nuvem-e-topologia-de-hospedagem) - Provedor de nuvem e topologia de hospedagem (VPS única, Docker como tecnologia de container)
- [ADR-022](#adr-022---organização-de-repositórios) - Organização de repositórios (monorepo, dois artefatos deployáveis)
- [ADR-024](#adr-024---pipeline-de-cicd) - Pipeline de CI/CD (ainda não priorizado)
- [ADR-025](#adr-025---estratégia-de-ambientes) - Estratégia de ambientes


# ADR-024 - Pipeline de CI/CD


# ADR-025 - Estratégia de ambientes

## Contexto

O FarmaUBS, mesmo em fase de piloto gratuito, atende farmácias reais de UBSs parceiras, operando sobre dados reais de estoque de medicamentos e, potencialmente, dados de pacientes (RF010, identificador via CNS/CPF opcional). Isso exige tratamento de ambiente mais cauteloso do que um projeto sem uso real, mesmo estando ainda em fase pré-receita.

Ao mesmo tempo, a restrição de custo mínimo já estabelecida no ADR-021 (hospedagem em VPS única) pesa contra a criação de infraestrutura adicional dedicada a ambientes intermediários. O ADR-023 já resolveu o ambiente de desenvolvimento local de cada desenvolvedor via `docker-compose.dev.yml`. Este ADR decide o que existe além do ambiente de desenvolvimento local: se há um ambiente de homologação formal, e como ele se relaciona com produção em termos de infraestrutura e custo.

Restrição adicional relevante: qualquer ambiente de homologação não pode utilizar dados reais de pacientes (CNS/CPF), exigência decorrente diretamente do NF010 do documento de requisitos original (proteção de dados pessoais conforme LGPD), não apenas uma boa prática de engenharia.

### Opções avaliadas

**A - Apenas ambiente de desenvolvimento local e produção, sem homologação formal**

Vantagens: nenhum custo ou complexidade adicional além do já decidido.

Desvantagens: toda mudança avança diretamente do ambiente local de um desenvolvedor júnior para o ambiente utilizado por farmacêuticos reais, operando sobre estoque real de medicamentos - risco desproporcional ao ganho de simplicidade, dado que o sistema já está em uso real por UBSs parceiras. Rejeitada por risco operacional, não por custo.

**B - Ambientes de homologação e produção como stacks Docker Compose isolados, compartilhando a mesma VPS**

Vantagens: mitiga o risco de mudanças não validadas alcançarem diretamente farmacêuticos reais, sem exigir uma segunda máquina. Cada ambiente (homologação e produção) roda como uma stack Docker Compose independente (nome de projeto distinto, ex. `farmaubs-hml` e `farmaubs-prod`), cada uma com seu próprio banco PostgreSQL, container de API e frontend, isoladas por rede Docker, ainda que compartilhando os mesmos recursos físicos da VPS. Estabelece um caminho de deploy com amortecedor real: mudanças são validadas em homologação antes de promovidas a produção, sem custo de infraestrutura adicional.

Desvantagens: sem isolamento de falha física entre os ambientes - uma falha da VPS (hardware, disco cheio) afeta homologação e produção simultaneamente; este risco já existia independentemente da existência de homologação, sendo o mesmo identificado no ADR-021, não um risco novo introduzido por esta decisão. Recursos de CPU/RAM da VPS são compartilhados entre os dois ambientes - suficiente para a volumetria atual, mas um gatilho de revisão explícito caso a VPS fique com recursos insuficientes.

**C - Ambientes de homologação e produção em VPS fisicamente separadas**

Vantagens: isolamento de falha completo entre ambientes.

Desvantagens: dobra o custo de infraestrutura da fase pré-receita para mitigar um risco que a opção B já resolve suficientemente bem no estágio atual do produto (poucas UBSs parceiras, baixa frequência de deploy). Desproporcional ao momento atual, na mesma linha de raciocínio que já levou à rejeição de opções mais custosas em ADRs anteriores (ADR-001, ADR-021).

## Decisão

Adotar a seguinte estratégia de ambientes:

1. **Desenvolvimento local**: já resolvido pelo ADR-023, individual por desenvolvedor, via `docker-compose.dev.yml`.
2. **Homologação**: stack Docker Compose isolada (`farmaubs-hml`), rodando na mesma VPS de produção definida no ADR-021, com banco de dados, API e frontend próprios, isolados por rede Docker da stack de produção. O ambiente de homologação utiliza exclusivamente **dados sintéticos ou anonimizados** - nunca dados reais de pacientes (CNS/CPF), reforçando a exigência do NF010.
3. **Produção**: stack Docker Compose isolada (`farmaubs-prod`), na mesma VPS, operando sobre dados reais das UBSs parceiras.
4. **Promoção entre ambientes**: a promoção de uma mudança de homologação para produção é **manual** nesta fase - uma pessoa da equipe valida o comportamento em homologação e decide explicitamente promover para produção. A automação desse fluxo é deliberadamente adiada para o ADR-024 (pipeline de CI/CD), ainda não priorizado no primeiro backlog, evitando antecipar uma decisão que pertence a outro ADR.

## Consequências

**Positivas**
- Reduz significativamente o risco de mudanças não validadas afetarem diretamente farmacêuticos reais operando sobre estoque real de medicamentos.
- Nenhum custo de infraestrutura adicional em relação ao já decidido no ADR-021 - homologação e produção compartilham a mesma VPS.
- Conformidade reforçada com o NF010 ao proibir explicitamente dados reais de paciente em homologação.

**Negativas / trade-offs assumidos**
- Ausência de isolamento de falha física entre homologação e produção - risco já existente desde o ADR-021, não agravado por esta decisão, mas também não mitigado por ela.
- Recursos de CPU/RAM compartilhados entre os dois ambientes na mesma VPS - a ser monitorado como gatilho de revisão.
- Promoção manual exige disciplina da equipe para efetivamente validar em homologação antes de promover - sem automação, o processo depende de comportamento consistente da equipe, a ser reforçado quando o ADR-024 for tratado.

## Revisão

Esta decisão deve ser revisitada caso:
- A VPS única apresente contenção de recursos mensurável entre homologação e produção, justificando a separação física em VPS distintas (opção C).
- O produto passe a gerar receita, viabilizando orçamento para infraestrutura de homologação fisicamente isolada.
- O ADR-024 (pipeline de CI/CD) seja priorizado, momento em que a promoção manual entre ambientes deve ser reavaliada para possível automação parcial ou total.

## Decisões relacionadas
- [ADR-021](#adr-021---provedor-de-nuvem-e-topologia-de-hospedagem) - Provedor de nuvem e topologia de hospedagem (VPS única, base desta decisão)
- [ADR-023](#adr-023---containerização-e-orquestração) - Containerização e orquestração (Docker Compose, estrutura de arquivos reaproveitada para homologação/produção)
- [ADR-024](#adr-024---pipeline-de-cicd) - Pipeline de CI/CD (ainda não priorizado; automação futura da promoção entre ambientes)


# ADR-026 - Observabilidade


# ADR-027 - Gestão de segredos e configuração

## Contexto

O sistema depende de diversas credenciais e valores de configuração sensíveis: credenciais de conexão ao PostgreSQL (ADR-015), segredo de assinatura de sessão (ADR-006), credenciais do serviço de e-mail transacional (RF001, RF003, RF022 - ainda sem ADR formal de integração), e futuramente qualquer chave de API de serviço de terceiro. Este ADR decide onde esses segredos residem e como cada ambiente (desenvolvimento local, homologação, produção - ADR-025) obtém o valor correto sem risco de vazamento.

Decisões anteriores restringem e orientam o espaço de opções:
- O ADR-023 já estabeleceu `docker-compose.dev.yml`/`.prod.yml` como mecanismo de diferenciação entre ambientes - a gestão de segredos deve se encaixar nesse padrão já existente, não introduzir um mecanismo paralelo.
- O ADR-022 (monorepo) favorece um único ponto de configuração acessível a backend e frontend, ainda que cada aplicação consuma apenas o que lhe é pertinente.
- O ADR-021 (VPS única, sem serviços gerenciados de hyperscaler) descarta de imediato cofres de segredo nativos de provedores de nuvem (ex.: AWS Secrets Manager), que exigiriam exatamente a infraestrutura já rejeitada por custo e complexidade desproporcionais.

### Opções avaliadas

**A - Arquivos `.env` por ambiente, nunca versionados, com `.env.example` versionado no repositório**

Vantagens: mecanismo simples e amplamente conhecido, de baixa curva de aprendizado para a equipe júnior. Integra-se diretamente ao Docker Compose já decidido no ADR-023, via diretiva `env_file`, com um arquivo `.env` distinto por ambiente (`.env.dev` local de cada desenvolvedor, `.env.hml` e `.env.prod` residentes apenas na VPS de produção/homologação definida no ADR-021/ADR-025). O arquivo `.env.example`, versionado no monorepo, documenta quais variáveis de configuração existem, sem expor valores reais, resolvendo o problema de onboarding sem risco de vazamento de segredo. Nenhuma infraestrutura nova, nenhum custo adicional.

Desvantagens: a distribuição do `.env.prod` para a VPS de produção é manual, sem automação - aceitável dado que a promoção entre ambientes já é manual por decisão do ADR-025, e o pipeline de CI/CD (ADR-024) ainda não foi priorizado. Não há rotação automática de segredo nem histórico de acesso - risco aceito nesta fase, dado o tamanho pequeno da equipe e a relação de confiança direta entre seus membros, registrado como gatilho de revisão.

**B - Cofre de segredos dedicado (ex.: HashiCorp Vault, Doppler, Infisical)**

Vantagens: rotação de segredo, auditoria de acesso, segredo nunca armazenado em texto plano em disco.

Desvantagens: introduz infraestrutura nova, seja autogerenciada (custo operacional adicional na VPS de custo mínimo) seja como dependência de um serviço de terceiro (custo financeiro recorrente). Resolve um problema de escala e conformidade que a equipe de 5 pessoas, nesta fase do produto, não possui - descartada por desproporção, na mesma linha de raciocínio já aplicada à rejeição de Redis no ADR-019 e de Kubernetes no ADR-023.

**C - Variáveis de ambiente definidas diretamente no sistema operacional da VPS, sem arquivo `.env`**

Vantagens: nenhuma vantagem de segurança real sobre a opção A, dado que o segredo continua residindo em texto plano em algum lugar do sistema.

Desvantagens: sem um arquivo `.env.example` versionado, não há forma acessível de documentar quais variáveis de configuração existem, prejudicando o onboarding da equipe de forma mais severa que a opção A, sem ganho de segurança equivalente.

## Decisão

Adotar **arquivos `.env` por ambiente**, nunca versionados no controle de código-fonte (`.gitignore` cobrindo `.env*`, com exceção explícita de `.env.example`), com a diretiva `env_file` do Docker Compose apontando para o arquivo correspondente a cada ambiente (desenvolvimento, homologação, produção), coerente com a estrutura de composição já definida nos ADR-023 e ADR-025.

Regras específicas de gestão de segredo adotadas:

1. **Segredo de assinatura de sessão** (ADR-006): gerado uma única vez por ambiente, nunca reaproveitado entre desenvolvimento, homologação e produção.
2. **Procedimento de rotação manual**: nesta fase, sem automação de rotação de segredo. Em caso de vazamento suspeito, o procedimento de rotação (substituição do valor no `.env` de produção seguida de reinício do container correspondente) deve estar documentado em local acessível a toda a equipe (ex.: `CONTRIBUTING.md` ou documento equivalente do monorepo), não apenas de conhecimento informal de quem configurou o ambiente originalmente.
3. **Nenhum segredo exposto em log**: nenhum segredo (credencial, token, senha) deve aparecer em log de aplicação, incluindo logs de erro que capturem corpo de requisição/resposta - corpo de requisição/resposta deve ser sanitizado antes de qualquer registro em log, ponto a ser reforçado quando a estratégia de observabilidade (ADR-026) for tratada formalmente.

## Consequências

**Positivas**
- Mecanismo simples e de baixa curva de aprendizado, plenamente integrado à estrutura de containerização já decidida.
- Onboarding facilitado pela documentação de variáveis via `.env.example`, sem exposição de valores reais.
- Nenhum custo ou complexidade de infraestrutura adicional.

**Negativas / trade-offs assumidos**
- Distribuição manual de segredos de produção, sem automação - risco aceito dado o estágio atual do projeto e a ausência de pipeline de CI/CD.
- Ausência de rotação automática e de trilha de auditoria de acesso a segredos - adequado ao tamanho e à confiança da equipe atual, mas não escalável indefinidamente.
- Segredos residem em texto plano nos arquivos `.env` das máquinas onde são utilizados (máquinas de desenvolvimento dos desenvolvedores e VPS de homologação/produção) - reforça a necessidade de disciplina individual de segurança (ex.: não compartilhar `.env` fora dos canais apropriados).

## Revisão

Esta decisão deve ser revisitada caso:
- A equipe cresça a ponto de a ausência de trilha de auditoria de acesso a segredos se tornar um risco real de rastreabilidade.
- Surja exigência contratual ou legal (ex.: cláusula de edital público) de rotação formal e auditável de segredos.
- O pipeline de CI/CD (ADR-024) seja priorizado, momento em que a distribuição de segredos para deploy automatizado precisa ser reavaliada, possivelmente introduzindo um mecanismo mais robusto que arquivos `.env` distribuídos manualmente.

## Decisões relacionadas
- [[ADR-006|Registro de Decisões de Arquitetura 2 ‐ Backend#adr-006---modelo-de-autenticação-e-autorização]]
 - Modelo de autenticação e autorização (segredo de sessão)
- [[ADR-015|Registro de Decisões de Arquitetura 4 ‐ Banco de Dados#adr-015---sgbd]] - SGBD (credenciais de conexão ao PostgreSQL)
- [ADR-021](#adr-021---provedor-de-nuvem-e-topologia-de-hospedagem) - Provedor de nuvem e topologia de hospedagem (VPS única, ausência de cofre de segredo gerenciado)
- [ADR-022](#adr-022---organização-de-repositórios) - Organização de repositórios (monorepo, `.env.example` compartilhado)
- [ADR-023](#adr-023---containerização-e-orquestração) - Containerização e orquestração (`env_file` no Docker Compose)
- [ADR-025](#adr-025---estratégia-de-ambientes) - Estratégia de ambientes (arquivo `.env` distinto por ambiente)
- [ADR-026](#adr-026---observabilidade) - Observabilidade (ainda não priorizado; sanitização de logs)

