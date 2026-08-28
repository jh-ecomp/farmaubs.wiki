### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 24/07/2026**

# ADR-030 - Estratégia de testes

## Contexto

A arquitetura hexagonal definida no ADR-003 isola o domínio (regras de negócio) da infraestrutura, com o objetivo explícito, entre outros, de tornar o domínio testável sem dependência de banco de dados ou framework web. Este ADR formaliza a estratégia de testes que se apoia nessa separação, além de tratar pontos de risco específicos já identificados por decisões anteriores:

- Multi-tenancy via Row-Level Security (ADR-002, ADR-016) é uma política de segurança que, se falhar silenciosamente, tem consequência grave - vazamento de dados entre municípios clientes.
- Controle de concorrência em operações de estoque via bloqueio pessimista (ADR-008) e o mecanismo de outbox pattern (ADR-004) são pontos onde erros sutis de concorrência e consistência tendem a se esconder.
- O ambiente de homologação (ADR-025) já existe como destino natural de validação antes de produção.
- A equipe de desenvolvimento é majoritariamente júnior, favorecendo uma estratégia objetiva e de fácil verificação em revisão de código, em vez de um framework de testes elaborado que exija julgamento experiente para ser aplicado corretamente.

### Camadas de teste avaliadas e adotadas

**A - Testes unitários de domínio (casos de uso e regras de negócio)**

Escopo: lógica pura contida nas portas da arquitetura hexagonal - cálculo de FEFO (RF010), sugestão de pedido mensal e regras de ponto de pedido/estoque de segurança (RF015), cálculo de curva ABC (RF019), entre outras regras de negócio relevantes. Executados com mock das portas de infraestrutura (repositório, e-mail, geração de arquivo), sem banco de dados real nem framework web em execução. A facilidade de escrever esses testes é, em si, um indicador da integridade da fronteira hexagonal definida no ADR-003 - dificuldade em isolar uma regra de negócio para teste unitário é sinal de vazamento dessa fronteira. Ferramenta: Jest, já integrado ao boilerplate padrão do NestJS (ADR-005).

**B - Testes de integração de adaptadores (contra banco de dados real)**

Escopo: verificação de que o adaptador de repositório aplica corretamente o escopo de tenant definido no ADR-016, que o `SELECT ... FOR UPDATE` do ADR-008 bloqueia como esperado sob concorrência, e que o mecanismo de outbox do ADR-004 grava e processa eventos corretamente. Executados contra um PostgreSQL real, não mockado, subido via Docker Compose (ADR-023), reaproveitando a mesma stack já utilizada no ambiente de desenvolvimento local, com um banco de dados de teste efêmero.

**Teste obrigatório de RLS**: por se tratar de uma camada de segurança crítica e silenciosa (ADR-002), é obrigatório um teste de integração dedicado que tenta deliberadamente ler ou escrever dados associados a um `municipio_id` diferente do contexto de sessão ativo, verificando que a política de RLS bloqueia o acesso. Este teste não é opcional e deve acompanhar qualquer mudança em política de RLS.

**C - Testes end-to-end (e2e) via API**

Escopo: os fluxos críticos de ponta a ponta descritos no NF001 (registro de entrada, registro de dispensa, geração de pedido, consulta de dashboard), executados chamando a API NestJS real contra um banco de dados de teste, sem mock. Cobertura seletiva, não exaustiva - os requisitos funcionais classificados como Essencial no documento de requisitos original são os candidatos primários; requisitos classificados como Importante ou Desejável não exigem cobertura e2e obrigatória nesta fase.

**D - Testes de frontend**

Escopo enxuto, compatível com uma equipe de um único desenvolvedor de frontend sem par: testes de componente para lógica de formulário crítica (ex.: validação de quantidade dispensada, seleção de lote sugerido por FEFO), utilizando Testing Library. Testes end-to-end de interface (ex.: Playwright, Cypress) não são adotados nesta fase - o custo de manutenção de e2e de UI para uma equipe de frontend de uma única pessoa tende a superar o benefício no estágio atual do produto; a cobertura de fluxo crítico de ponta a ponta já é obtida pela camada C, testando via API.

### Meta de cobertura

Foi deliberadamente rejeitada uma meta percentual genérica de cobertura de código, por ser uma métrica facilmente satisfeita com testes triviais sem valor real de verificação. Em seu lugar, adota-se uma **regra de obrigatoriedade por tipo de mudança**, mais objetiva de seguir por uma equipe júnior e diretamente direcionada aos pontos de maior risco já identificados pelos ADRs anteriores.

## Decisão

Adotar as quatro camadas de teste descritas acima (unitário de domínio, integração de adaptadores, e2e via API, componente de frontend), com a seguinte regra de obrigatoriedade por tipo de mudança, aplicada em revisão de código:

1. Todo caso de uso novo no domínio (ADR-003) exige teste unitário correspondente antes do merge.
2. Toda mudança em política de Row-Level Security ou em lógica de bloqueio de concorrência de estoque (ADR-008) exige teste de integração correspondente antes do merge, sem exceção, dado o risco de segurança e de integridade de dados associado.
3. Todo requisito funcional classificado como Essencial no documento de requisitos original deve ter pelo menos um teste e2e cobrindo o caminho feliz, antes de ser disponibilizado no primeiro piloto real com as UBSs parceiras.

**Onde os testes são executados**: localmente, pelo desenvolvedor, antes de cada push - sem gate automático de execução obrigatória nesta fase, já que o pipeline de CI/CD (ADR-024) ainda não foi priorizado no primeiro backlog. Testes de integração e e2e sobem o banco de dados de teste via Docker Compose (ADR-023), reaproveitando o mesmo modelo mental já usado no ambiente de desenvolvimento local. O gate de qualidade, nesta fase, é a revisão de código humana, com verificação explícita da regra de obrigatoriedade acima por parte do revisor.

## Consequências

**Positivas**
- Estratégia de testes objetiva e de fácil verificação em revisão de código, adequada ao perfil majoritariamente júnior da equipe.
- Cobertura obrigatória concentrada exatamente nos pontos de maior risco já identificados pelos ADRs anteriores (RLS, concorrência de estoque, fluxos essenciais), em vez de dispersa por uma meta percentual genérica.
- A dificuldade de escrever testes unitários de domínio funciona como um sinal precoce de degradação da fronteira hexagonal definida no ADR-003.

**Negativas / trade-offs assumidos**
- Sem gate automático de CI nesta fase, a aplicação da regra de obrigatoriedade depende de disciplina de revisão de código humana - risco de inconsistência que deve ser reforçado explicitamente pelo desenvolvedor sênior até que o ADR-024 seja tratado.
- Ausência de testes e2e de interface (UI) significa que regressões visuais ou de interação de frontend não detectadas pelos testes de componente só serão percebidas manualmente - aceito dado o tamanho da equipe de frontend nesta fase.
- Requisitos funcionais não classificados como Essencial não têm cobertura e2e obrigatória, ficando expostos a um risco maior de regressão não detectada automaticamente.

## Revisão

Esta decisão deve ser revisitada caso:
- O ADR-024 (pipeline de CI/CD) seja priorizado, momento em que a execução de testes deve ser automatizada como gate de merge, em vez de depender de disciplina manual.
- A ausência de testes e2e de UI se mostre, na prática, insuficiente à medida que a equipe de frontend cresça além de um único desenvolvedor.
- A regra de obrigatoriedade por tipo de mudança se mostre insuficiente para prevenir regressões reais observadas em produção, justificando a extensão da cobertura obrigatória a outras categorias de mudança.

## Decisões relacionadas
- [[ADR-002|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-002---estratégia-de-multi-tenancy]] / ADR-016 - Multi-tenancy e Row-Level Security (teste de integração obrigatório)
- [[ADR-003|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-003---arquitetura-interna-do-backend-hexagonal--ports--adapters]] - Arquitetura interna do backend (base da testabilidade do domínio)
- [[ADR-004|Registro de Decisões de Arquitetura 1 ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (outbox pattern, testes de integração)
- [[ADR-008|Registro de Decisões de Arquitetura 2 ‐ Backend#adr-008---consistência-transacional-em-operações-de-estoque]] - Consistência transacional em operações de estoque (teste de integração obrigatório)
- [[ADR-023|Registro de Decisões de Arquitetura 5 ‐ CI CD e Infraestrutura#adr-023---containerização-e-orquestração]] - Containerização e orquestração (banco de teste via Docker Compose)
- [[ADR-024|Registro de Decisões de Arquitetura 5 ‐ CI CD e Infraestrutura#adr-024---pipeline-de-cicd]] - Pipeline de CI/CD (ainda não priorizado; automação futura do gate de testes)
- [[ADR-025|Registro de Decisões de Arquitetura 5 ‐ CI CD e Infraestrutura#adr-025---estratégia-de-ambientes]] - Estratégia de ambientes (homologação como destino de validação e2e)


# ADR-032 - Acessibilidade Digital

## Contexto

A necessidade de acessibilidade digital foi confirmada como lacuna real do documento de requisitos original durante a fase de levantamento de requisitos arquiteturais (Q4). Essa necessidade já influenciou a escolha de framework de frontend no ADR-011, que priorizou React parcialmente pela maturidade de seu ecossistema de bibliotecas de componentes acessíveis (Radix UI/shadcn-ui). Este ADR formaliza o padrão de acessibilidade a ser seguido e o mecanismo de verificação de conformidade, de forma que a escolha do ADR-011 tenha um critério objetivo de "pronto" por trás dela.

Duas referências de acessibilidade digital são relevantes no contexto brasileiro:

- **WCAG** (Web Content Accessibility Guidelines): padrão internacional, com níveis de conformidade A, AA e AAA, adotado como referência técnica pela ampla maioria das legislações de acessibilidade do mundo, incluindo a Lei Brasileira de Inclusão.
- **e-MAG** (Modelo de Acessibilidade em Governo Eletrônico): padrão brasileiro específico para sítios e sistemas do governo, apoiado fortemente em WCAG, mas com adição de itens voltados a portais de atendimento ao cidadão leigo (linguagem simplificada, mapa do site, glossário de termos).

O FarmaUBS não é um portal de atendimento ao cidadão comum - é uma ferramenta de trabalho de uso interno e autenticado por farmacêuticos, cujo vocabulário técnico já é exigido pelo NF001 do documento de requisitos ("nomenclaturas devem seguir o vocabulário já utilizado pelos farmacêuticos"). Ao mesmo tempo, o roadmap comercial B2G confirmado no ADR-001 (venda futura à Secretaria de Saúde) torna relevante demonstrar conformidade com um padrão de acessibilidade reconhecido, como diferencial defensável em processos de contratação pública futuros.

### Opções avaliadas

**A - WCAG 2.1 nível AA como padrão-alvo, com e-MAG referenciado apenas nos pontos tecnicamente aplicáveis a um sistema interno**

Vantagens: nível AA é a referência prática adotada pela ampla maioria das legislações de acessibilidade relevantes, incluindo a brasileira - nem o mínimo raso do nível A, nem o padrão raramente exigido na prática do nível AAA, que inclui critérios como ausência total de linguagem figurada, inviável para um sistema de domínio técnico farmacêutico como este. Direciona objetivamente o uso da biblioteca de componentes já escolhida no ADR-011, cujos componentes primitivos (Radix UI) são desenhados nativamente para atender ao nível AA. Critério claro o suficiente para verificação por ferramenta automatizada, sem depender de julgamento subjetivo de um desenvolvedor júnior sobre o que constitui acessibilidade suficiente.

Desvantagens: não cobre, isoladamente, itens de usabilidade cognitiva mais amplos que o e-MAG completo endereçaria - aceitável dado que o público-alvo do sistema é um profissional treinado, não um cidadão leigo.

**B - e-MAG completo**

Vantagens: conformidade total com o padrão brasileiro específico de governo eletrônico.

Desvantagens: escopo desproporcional a um sistema interno autenticado de uso profissional - critérios como linguagem simplificada para leigo e glossário de termos contradiriam diretamente o NF001, que exige vocabulário técnico do próprio domínio farmacêutico. Descartada por desproporção, na mesma linha de raciocínio já aplicada a outras decisões de escopo deste projeto.

**C - "Melhor esforço", sem padrão formal definido**

Vantagens: nenhum esforço adicional de definição de critério.

Desvantagens: sem uma barra objetiva, cada desenvolvedor júnior aplicaria um critério próprio, ou nenhum, tornando a conformidade inverificável em revisão de código e impossível de comprovar caso um edital público futuro exija evidência formal. Descartada pela mesma razão que motivou a rejeição de uma meta de cobertura de testes genérica no ADR-030 - padrões vagos não são seguidos na prática por uma equipe júnior sem critério objetivo.

## Decisão

Adotar **WCAG 2.1 nível AA** como padrão-alvo de acessibilidade digital do FarmaUBS, com verificação de conformidade em duas camadas:

1. **Verificação automatizada**:
   - `eslint-plugin-jsx-a11y` integrado ao processo de lint do frontend, identificando violações de acessibilidade no momento da escrita do código, antes mesmo da abertura de um pull request.
   - `axe-core` integrado aos testes de componente já definidos no ADR-030 (via Testing Library), reaproveitando a infraestrutura de testes já decidida, sem introdução de ferramenta nova de teste.

2. **Verificação manual pontual**:
   - Checklist de navegação por teclado (ordem lógica de tabulação, indicador de foco visível) aplicado aos fluxos de tela do frontend.
   - Teste com leitor de tela (ex.: NVDA, gratuito) nos fluxos correspondentes aos requisitos funcionais classificados como Essencial no documento de requisitos original, antes do primeiro piloto real com as UBSs parceiras - mesmo critério de "requisito Essencial como linha de corte" já adotado no ADR-030 para testes end-to-end.

**Critério de aprovação em revisão de código**: qualquer componente novo de interface que apresente falha identificada pelo `axe-core` ou pelo lint de acessibilidade não é aprovado em revisão de código - mesmo modelo de regra de obrigatoriedade objetiva já adotado no ADR-030 para testes, em substituição a uma meta abstrata de conformidade.

## Consequências

**Positivas**
- Padrão de acessibilidade objetivo e verificável, evitando dependência de julgamento subjetivo de desenvolvedores júnior.
- Verificação automatizada integrada ao fluxo de desenvolvimento já existente (lint e testes de componente do ADR-030), sem introdução de ferramental adicional significativo.
- Escopo proporcional ao contexto de uso real do sistema - ferramenta interna profissional, não portal público - evitando o esforço desnecessário de aplicar e-MAG na íntegra.
- Diferencial defensável em processos de contratação pública futuros, dado o roadmap comercial B2G do ADR-001.

**Negativas / trade-offs assumidos**
- Verificação automatizada (lint e axe-core) não substitui integralmente testes manuais com usuários reais de tecnologia assistiva - a verificação manual pontual definida cobre apenas os fluxos Essenciais antes do piloto, não a totalidade do sistema.
- A equipe de frontend (um único desenvolvedor júnior) precisa internalizar o hábito de interpretar e corrigir as falhas apontadas pelo lint e pelo axe-core, exigindo suporte inicial do desenvolvedor sênior até a formação desse hábito.

## Revisão

Esta decisão deve ser revisitada caso:
- Um contrato ou edital público futuro exija formalmente conformidade com e-MAG completo, ou com um nível de WCAG distinto do AA.
- A verificação manual pontual revele, nos fluxos Essenciais, barreiras de acessibilidade não capturadas pela verificação automatizada, indicando necessidade de ampliar a cobertura de testes manuais para outros fluxos do sistema.

## Decisões relacionadas
- [[ADR-011|Registro de Decisões de Arquitetura 3 ‐ Frontend#adr-011---framework-de-front-end]] - Framework de frontend (React, escolhido em parte pela maturidade do ecossistema de acessibilidade)
- [ADR-030](##adr-011---estratégia-de-testes) - Estratégia de testes (reaproveitamento da infraestrutura de testes de componente e do critério de requisito Essencial)
