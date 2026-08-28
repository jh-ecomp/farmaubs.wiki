# Registro de Decisões de Arquitetura III ‐ Frontend

### Status
**🟢 Decidido e documentado**<br/>
**🗓️ Última atualização em 20/07/2026**

## ADR-011 - Framework de frontend

### Contexto

O frontend do FarmaUBS será desenvolvido por um único desenvolvedor júnior, sem par de frontend para revisão contínua no dia a dia. Este ADR decide o framework a ser adotado, considerando:

- A ausência de um segundo desenvolvedor de frontend favorece um framework com estrutura clara e boas práticas incorporadas, reduzindo o número de decisões fragmentadas que precisariam ser tomadas isoladamente por um desenvolvedor júnior sem revisão de par.
- A necessidade de acessibilidade digital (WCAG/e-MAG), identificada como lacuna do documento de requisitos original, precisa nascer junto com a escolha do framework e de sua biblioteca de componentes, não ser corrigida posteriormente - retrabalho de acessibilidade após a construção das telas tende a exigir reescrita componente a componente.
- A necessidade futura de resiliência offline (ADR-014, ainda a ser detalhado), o que torna relevante a maturidade do ecossistema de PWA/service worker do framework escolhido.
- O consumo da API REST definida no ADR-007, favorecendo um ecossistema fortemente tipado para reduzir erros de integração entre frontend e backend.
- Consistência com o critério de mercado de trabalho e material de estudo em português já utilizado na escolha do backend (ADR-005), relevante para contratação futura e suporte à equipe júnior.
- A predominância de dashboards com gráficos (RF018, RF019 - curva ABC, indicadores) e formulários intensivos (a maior parte das telas do sistema), favorecendo ecossistemas maduros de bibliotecas de gráfico e de formulário.

#### Opções avaliadas

**A - React (com Vite)**

Vantagens: maior mercado de trabalho no Brasil e maior volume de material de estudo em português entre as opções avaliadas, na mesma linha de raciocínio que favoreceu Node.js no ADR-005. Ecossistema de bibliotecas de componentes acessíveis por padrão (ex.: Radix UI, React Aria, e a combinação shadcn/ui) é o mais maduro entre as opções avaliadas, endereçando diretamente a exigência de acessibilidade sem exigir conhecimento profundo de ARIA por parte do desenvolvedor júnior. Ecossistema robusto de PWA/service worker (ex.: Workbox) para a futura implementação do padrão de resiliência offline do ADR-014. Ecossistema maduro de bibliotecas de gráfico (Recharts, Chart.js) para os dashboards de indicadores.

Desvantagens: React não é um framework completo por si só - decisões de roteamento, cliente HTTP e formulários ficam em aberto, a serem resolvidas em ADRs subsequentes (ADR-012, ADR-013), não sendo uma lacuna desta decisão, mas uma característica a ser reconhecida.

**B - Vue 3 (com Vite)**

Vantagens: curva de aprendizado geralmente considerada mais suave que React para iniciantes, com single-file components favorecendo organização intuitiva de HTML/CSS/JS. Documentação oficial de alta qualidade, com boa presença de comunidade brasileira.

Desvantagens: mercado de trabalho no Brasil significativamente menor que React, pesando contra a contratação futura. Ecossistema de bibliotecas de componentes acessíveis (PrimeVue, Vuetify) existe e é adequado, porém menos maduro e menos referenciado que o do React.

**C - Angular**

Vantagens: framework mais completo, com roteamento, formulários reativos, cliente HTTP e injeção de dependência inclusos, reduzindo o número de decisões fragmentadas que um desenvolvedor júnior sozinho precisaria tomar. A filosofia de módulos e injeção de dependência do Angular é estruturalmente semelhante à do NestJS já adotado no backend (ADR-005), o que facilitaria suporte direto do desenvolvedor sênior ao frontend, caso necessário. Angular Material oferece boa acessibilidade por padrão.

Desvantagens: curva de aprendizado mais íngreme que Vue e React neste estágio, com RxJS como peça central do framework representando um obstáculo real para um único desenvolvedor júnior sem par de revisão. Mercado de trabalho no Brasil menor que React.

**D - Svelte / SvelteKit**

Vantagens: menos boilerplate, sintaxe enxuta, boa performance.

Desvantagens: ecossistema de bibliotecas de componentes acessíveis prontas ainda imaturo comparado às demais opções, contrariando diretamente a exigência de acessibilidade nascer junto com a escolha do framework. Mercado de trabalho e material de estudo em português significativamente menores, aumentando o risco de falta de suporte de comunidade quando o desenvolvedor júnior encontrar dificuldades.

### Decisão

Adotar **React, com Vite** como ferramenta de build, como framework de frontend do FarmaUBS.

A escolha é orientada primariamente pela combinação entre maturidade do ecossistema de acessibilidade (via bibliotecas construídas sobre primitivos acessíveis, como Radix UI/shadcn-ui, a serem detalhadas no ADR de biblioteca de componentes), curva de aprendizado adequada a um único desenvolvedor júnior sem par de revisão, consistência com o critério de mercado de trabalho e material de estudo em português já aplicado ao backend no ADR-005, maturidade de ecossistema de PWA para a futura resiliência offline (ADR-014), e maturidade de bibliotecas de gráfico para os dashboards de indicadores (RF018, RF019).

A vantagem de sinergia estrutural do Angular com o NestJS do backend foi reconhecida como um argumento válido, mas de peso insuficiente diante do cenário de um único desenvolvedor júnior de frontend sem par - cenário em que a curva de aprendizado mais suave e o ecossistema de acessibilidade mais maduro do React pesam mais.

### Consequências

**Positivas**
- Ecossistema de componentes acessíveis maduro reduz o risco de retrabalho futuro de acessibilidade, endereçando a lacuna identificada no documento de requisitos original.
- Consistência de critério de contratação e suporte de comunidade em português com a decisão já tomada para o backend.
- Ecossistema de PWA maduro facilita a implementação futura do padrão de resiliência offline definido no ADR-014.
- Ecossistema de bibliotecas de gráfico maduro atende diretamente às necessidades de RF018 e RF019.

**Negativas / trade-offs assumidos**
- Por não ser um framework completo, decisões de roteamento, cliente HTTP e gerenciamento de formulários precisam ser tomadas separadamente (ADR-012, ADR-013), exigindo disciplina para manter essas escolhas consistentes ao longo do desenvolvimento, já que não há um "caminho único" imposto pelo framework como aconteceria com Angular.
- A ausência de estrutura organizacional imposta pelo framework exige que o desenvolvedor sênior estabeleça, ainda que de forma enxuta, convenções de organização de pastas e componentes para o desenvolvedor júnior seguir desde o início.

### Revisão

Esta decisão deve ser revisitada caso:
- A ausência de estrutura imposta pelo React se mostre, na prática, um obstáculo real para o desenvolvedor júnior sozinho, a ponto de exigir um framework mais opinativo.
- A equipe de frontend cresça para múltiplos desenvolvedores, cenário em que a maior estruturação imposta por um framework como Angular poderia voltar a ser vantajosa.

### Decisões relacionadas
- [[ADR-005|Registro de Decisões de Arquitetura II ‐ Backend#adr-005---linguagem-e-framework-do-backend]] - Linguagem e framework do backend (critério de mercado de trabalho e material em português)
- [[ADR-007|Registro de Decisões de Arquitetura II ‐ Backend#adr-007---estratégia-de-api]] - Estratégia de API (consumida pelo frontend definido aqui)
- [ADR-012](#adr-012---estratégia-de-renderização) - Estratégia de renderização
- [ADR-013](#adr-013---gerenciamento-de-estado-no-cliente) - Gerenciamento de estado no cliente
- [ADR-014](#adr-014---resiliência-offlineconexão-instável) - Resiliência offline/conexão instável

## ADR-012 - Estratégia de renderização

### Contexto

O ADR-011 definiu React com Vite como framework de frontend. Este ADR decide a estratégia de renderização: renderização no cliente (SPA/CSR), renderização no servidor (SSR) ou geração estática (SSG).

Fatores relevantes deste contexto:
- O FarmaUBS é um sistema **inteiramente autenticado** - não há nenhuma tela pública de conteúdo (RF002 exige login para acesso a qualquer funcionalidade). Não há, portanto, necessidade de indexação por mecanismos de busca (SEO), que é a principal motivação usual para SSR ou SSG.
- NF007 exige carregamento inicial do dashboard e telas principais em até 3 segundos em conexão de 10 Mbps - um requisito atendível por uma SPA bem construída, sem necessidade de renderização no servidor para atingi-lo.
- O conteúdo exibido é altamente dinâmico e específico do usuário autenticado (estoque da sua unidade, seus indicadores, seu histórico) - SSG não se aplica, pois pressupõe conteúdo majoritariamente estático, conhecido em tempo de build.
- SSR exigiria manter um processo Node de servidor rodando para renderização, adicionando uma peça de infraestrutura e complexidade operacional que não tem contrapartida de benefício, dado que não há necessidade de SEO nem de melhorar o tempo de primeira renderização para usuário não autenticado (a tela de login é a única acessível sem autenticação, e é uma tela simples).
- A resiliência offline planejada para o ADR-014 (ainda a ser detalhado) é mais naturalmente implementada sobre uma SPA com service worker do que sobre um modelo de renderização híbrida servidor/cliente, que introduz complexidade adicional de sincronização entre o que foi renderizado no servidor e o que é gerenciado offline no cliente.
- Restrição de custo mínimo de infraestrutura (herdada desde o ADR-001): uma SPA construída com Vite é servida como arquivos estáticos, podendo ser hospedada em qualquer CDN ou servidor HTTP simples, sem exigir um processo Node dedicado à renderização.

#### Opções avaliadas

**A - SPA / Client-Side Rendering (Vite, sem framework de meta-renderização)**

Vantagens: build gerado como arquivos estáticos, hospedáveis em qualquer servidor HTTP simples ou CDN, sem processo Node de servidor dedicado à renderização - custo de infraestrutura mínimo. Modelo mental mais simples para o desenvolvedor júnior de frontend, sem a distinção entre código de servidor e código de cliente que frameworks SSR exigem. Compatibilidade natural com a futura implementação de resiliência offline via service worker (ADR-014), sem a complexidade adicional de sincronizar renderização de servidor com cache offline no cliente. Atende ao requisito de tempo de carregamento (NF007) sem necessidade de renderização no servidor, dado que o sistema não precisa otimizar para usuário não autenticado.

Desvantagens: sem benefício de SEO ou de renderização otimizada para o primeiro carregamento antes da autenticação - irrelevante neste contexto, pois não há necessidade de SEO e a única tela pré-autenticação (login) é simples.

**B - SSR (ex.: Next.js)**

Vantagens: melhor SEO e tempo de primeira renderização para conteúdo público - nenhum dos dois benefícios se aplica a este sistema, que é inteiramente autenticado.

Desvantagens: exige um processo Node de servidor dedicado à renderização, adicionando infraestrutura e complexidade operacional sem contrapartida de benefício real neste contexto. Introduz a necessidade de o desenvolvedor júnior de frontend distinguir entre código executado no servidor e no cliente, uma fonte adicional de complexidade e de possíveis erros sutis (ex.: uso indevido de APIs de navegador em código de servidor). Adiciona fricção à futura implementação de resiliência offline (ADR-014), que se apoia mais naturalmente em uma SPA com service worker.

**C - SSG (Static Site Generation)**

Vantagens: desempenho máximo de carregamento para conteúdo conhecido em tempo de build.

Desvantagens: inaplicável a este sistema - o conteúdo é inteiramente dinâmico e específico do usuário autenticado, não havendo página cujo conteúdo possa ser gerado antecipadamente em tempo de build.

### Decisão

Adotar **SPA (Client-Side Rendering)**, construída com Vite, como estratégia de renderização do frontend do FarmaUBS. A aplicação é compilada como um conjunto de arquivos estáticos (HTML mínimo, JavaScript, CSS), servidos por qualquer servidor HTTP simples ou CDN, com toda a renderização de conteúdo autenticado ocorrendo no navegador do usuário após o carregamento inicial e a chamada à API REST definida no ADR-007.

### Consequências

**Positivas**
- Custo de infraestrutura mínimo - nenhum processo de servidor dedicado à renderização é necessário, apenas hospedagem de arquivos estáticos.
- Modelo mental único (sem distinção servidor/cliente) para o desenvolvedor júnior de frontend, reduzindo superfície de erro.
- Base natural para a futura implementação de resiliência offline via service worker (ADR-014), sem complexidade adicional de sincronização servidor/cliente.
- Atende ao requisito de tempo de carregamento (NF007) sem necessidade de renderização no servidor.

**Negativas / trade-offs assumidos**
- Ausência de otimização de SEO e de primeira renderização para conteúdo público - aceito integralmente, dado que o sistema é inteiramente autenticado e não há necessidade de indexação por mecanismos de busca.
- O carregamento inicial da SPA (antes da hidratação/renderização da primeira tela) depende do tamanho do bundle JavaScript - a ser monitorado para garantir conformidade contínua com NF007 à medida que o sistema cresce, com técnicas de divisão de código (code splitting) aplicadas conforme necessário.

### Revisão

Esta decisão deve ser revisitada caso:
- Surja um requisito futuro de conteúdo público indexável (ex.: uma landing page comercial do produto) - cenário em que SSR ou SSG poderiam ser avaliados para essa parte específica, sem necessariamente afetar a aplicação autenticada.
- O tamanho do bundle JavaScript cresça a ponto de comprometer o requisito de tempo de carregamento (NF007) mesmo após aplicação de divisão de código.

### Decisões relacionadas
- [[ADR-007|Registro de Decisões de Arquitetura II ‐ Backend#adr-007---estratégia-de-api]] - Estratégia de API (consumida via chamadas HTTP do cliente)
- [ADR-011](#adr-011---framework-de-front-end) - Framework de frontend (React com Vite)
- [ADR-014](#adr-014---resiliência-offlineconexão-instável) - Resiliência offline/conexão instável

## ADR-013 - Gerenciamento de estado no cliente

### Contexto

O ADR-011 e o ADR-012 definiram React com Vite e renderização client-side (SPA) como base do frontend. É necessário decidir como o estado da aplicação é gerenciado no cliente.

Esta decisão distingue dois tipos de estado, de natureza diferente, que costumam ser confundidos quando tratados por uma única ferramenta:

- **Estado de servidor**: dados que se originam da API REST (ADR-007) - estoque, medicamentos, dispensas, indicadores, pedidos. Este estado precisa de cache, revalidação, tratamento de carregamento/erro e, eventualmente, sincronização em segundo plano.
- **Estado de cliente/UI**: dados que existem apenas no navegador e não vêm da API - usuário autenticado atual (e seu escopo de `municipio_id`/`unidade_id`, herdado da sessão do ADR-006), estado de abertura de menus/modais, filtros temporários de formulário antes de submissão.

Dado que o frontend será mantido por um único desenvolvedor júnior, a decisão favorece minimizar a quantidade de conceitos e bibliotecas distintas a aprender, evitando tanto a subutilização de uma ferramenta poderosa demais quanto a reimplementação manual de funcionalidades (cache, revalidação) já resolvidas por bibliotecas maduras.

#### Opções avaliadas

**A - TanStack Query (para estado de servidor) + Context/useState do React (para estado de cliente/UI)**

Vantagens: TanStack Query resolve cache, revalidação, novas tentativas em caso de falha de rede e estados de carregamento/erro para chamadas à API REST do ADR-007 com pouquíssimo código boilerplate - reduzindo diretamente a quantidade de lógica que o desenvolvedor júnior precisaria escrever manualmente. Ao usar hooks de mutação (`useMutation`) para toda escrita via API, cria-se naturalmente um ponto único e centralizado por onde passam todas as chamadas de escrita - relevante como base para o ADR-014. Para o estado de cliente/UI, que neste sistema é predominantemente simples (usuário autenticado, preferências de interface), o Context e o `useState` nativos do React são suficientes, sem necessidade de uma biblioteca de gerenciamento de estado global dedicada.

Desvantagens: exige que o desenvolvedor júnior aprenda a distinguir conceitualmente estado de servidor de estado de cliente - uma curva de aprendizado inicial pequena, mas necessária para não misturar os dois indevidamente.

**B - Redux Toolkit (estado global único para servidor e cliente)**

Vantagens: ferramenta madura e amplamente documentada, com grande histórico de uso em aplicações React de todos os tamanhos.

Desvantagens: Redux foi originalmente desenhado para estado de cliente, e usá-lo também para estado de servidor exige reimplementar manualmente cache, revalidação e novas tentativas que o TanStack Query já resolve prontos - mais código boilerplate para o desenvolvedor júnior escrever e manter. Para a proporção de estado de cliente/UI deste sistema (pequena, comparada ao volume de dados vindos da API), a estrutura de Redux (actions, reducers, store) é desproporcional.

**C - Zustand (estado global leve para servidor e cliente)**

Vantagens: API mais simples que Redux, menos boilerplate.

Desvantagens: assim como Redux, não resolve nativamente cache e revalidação de dados de servidor - precisaria ser combinado com uma solução de estado de servidor de qualquer forma. Como o estado de cliente/UI deste sistema é simples o suficiente para o Context nativo do React, a introdução do Zustand adicionaria uma dependência sem benefício claro sobre a opção A.

### Decisão

Adotar uma separação explícita de responsabilidades:

- **Estado de servidor**: gerenciado por **TanStack Query**, com toda leitura de dados da API REST (ADR-007) implementada via `useQuery` e toda escrita via `useMutation`. Isso centraliza as chamadas de escrita da aplicação em um único ponto de acesso a dados, servindo como base para o ADR-014.
- **Estado de cliente/UI**: gerenciado por **Context API e `useState`/`useReducer` nativos do React**, sem biblioteca de gerenciamento de estado global dedicada nesta fase. O contexto de autenticação (usuário atual, perfil, escopo `municipio_id`/`unidade_id` herdado da sessão do ADR-006) é implementado como um Context de nível superior da aplicação.

### Consequências

**Positivas**
- Redução significativa de código boilerplate para lidar com cache, revalidação e tratamento de erro de chamadas à API, adequado ao perfil de um único desenvolvedor júnior.
- Separação clara entre dado que vem do servidor e dado que existe apenas na interface, evitando a confusão comum de tratar os dois com a mesma ferramenta.
- Centralização das chamadas de mutação via TanStack Query cria o ponto de extensão necessário para a resiliência offline detalhada no ADR-014.

**Negativas / trade-offs assumidos**
- Caso o estado de cliente/UI cresça em complexidade ao longo do tempo (múltiplos contextos aninhados, lógica de derivação de estado complexa), pode ser necessário introduzir uma biblioteca de estado global dedicada (Zustand ou similar) - decisão adiada para quando essa necessidade for real, não hipotética.

### Revisão

Esta decisão deve ser revisitada caso:
- O estado de cliente/UI cresça a ponto de o uso de múltiplos Contexts aninhados se tornar difícil de manter ou gerar re-renderizações desnecessárias de forma mensurável.

### Decisões relacionadas
- [[ADR-006|Registro de Decisões de Arquitetura II ‐ Backend#adr-006---modelo-de-autenticação-e-autorização]] - Modelo de autenticação e autorização (origem do contexto de usuário/escopo de tenant)
- [[ADR-007|Registro de Decisões de Arquitetura II ‐ Backend#adr-007---estratégia-de-api]] - Estratégia de API (consumida via TanStack Query)
- [ADR-011](#adr-011---framework-de-front-end) - Framework de frontend (React)
- [ADR-014](#adr-014---resiliência-offlineconexão-instável) - Resiliência offline/conexão instável (apoiada na centralização de mutações via TanStack Query)

## ADR-014 - Resiliência offline/conexão instável

### Contexto

O documento de requisitos original trata parcialmente da resiliência a falhas de conexão: NF005 exige que registros de entrada e dispensa em curso não sejam perdidos em caso de queda de conexão, com rascunhos salvos automaticamente a cada 30 segundos. Esta necessidade foi confirmada como real e mais ampla do que o NF005 cobre - unidades de saúde podem ter conectividade instável, e o risco de perda de trabalho (ou de bloqueio total de uso durante uma queda breve de conexão) é uma lacuna a ser tratada.

Esta decisão é explicitamente de **padrão arquitetural**, não de implementação completa de um modo offline-first nesta fase. O objetivo é decidir uma abordagem que crie o "gancho" necessário na camada de dados do frontend, de forma que uma capacidade offline mais completa possa ser adicionada no futuro sem exigir reescrita da camada de acesso a dados construída agora - o mesmo raciocínio de proporcionalidade já aplicado ao *outbox pattern* do ADR-004.

Base já estabelecida pelos ADRs anteriores: o ADR-013 centralizou toda leitura e escrita de dados via TanStack Query (`useQuery`/`useMutation`), o que já cria um ponto único de acesso a dados na aplicação - nenhum componente de UI faz chamada direta à API por conta própria.

#### Opções avaliadas

**A - Chamadas diretas à API espalhadas pelos componentes, sem camada de acesso a dados centralizada, tratando offline apenas quando necessário no futuro**

Vantagens: nenhum esforço adicional agora.

Desvantagens: sem um ponto único de acesso a dados, adicionar qualquer capacidade offline no futuro exigiria localizar e modificar cada chamada de API espalhada pela aplicação - um retrabalho equivalente a reescrever a camada de dados inteira. Esta opção já está descartada de fato pela decisão do ADR-013, que centralizou o acesso a dados via TanStack Query.

**B - Centralizar toda mutação por trás da camada de TanStack Query (já decidida no ADR-013) como o único "ponto de costura", com capacidade offline completa (fila local persistente, sincronização em segundo plano) adiada para uma iteração futura, informada por dados reais de campo**

Vantagens: aproveita a centralização de acesso a dados já decidida no ADR-013 sem esforço adicional de reestruturação. Permite adicionar, no futuro, uma fila de mutações persistente (ex.: IndexedDB) e sincronização em segundo plano (Background Sync API) *sob* a camada de mutação já existente, sem tocar em componentes de UI - os componentes continuam apenas chamando os mesmos hooks de mutação. Evita implementar, nesta fase inicial, um mecanismo de fila offline e resolução de conflito completo antes mesmo de o fluxo online básico estar validado em uso real - quantidade de esforço proporcional ao estágio do produto.

Desvantagens: nesta fase, uma queda de conexão durante uma mutação ainda resulta em falha visível ao usuário (com nova tentativa manual), não em enfileiramento automático transparente - a resiliência efetiva a quedas de conexão fica limitada ao autosave de rascunho já previsto em NF005, até que a fila offline seja implementada.

**C - Implementar arquitetura offline-first completa já nesta fase (fila de mutações em IndexedDB, sincronização em segundo plano, resolução de conflitos)**

Vantagens: resolve o problema de resiliência offline de forma completa desde o início.

Desvantagens: introduz complexidade significativa (gerenciamento de fila local, resolução de conflitos entre estado local e remoto, testes de cenários de sincronização) para um único desenvolvedor júnior de frontend, antes mesmo de o fluxo básico online estar validado em uso real pelas UBSs parceiras. Não há ainda dado de campo sobre a frequência e o padrão real de quedas de conexão nas unidades parceiras que justifique o desenho de uma solução completa agora - o desenho de resolução de conflitos, em particular, depende de entender esse padrão real de uso.

### Decisão

Adotar o **padrão de centralização de mutações via TanStack Query** (opção B) como o "ponto de costura" para resiliência offline, com as seguintes definições:

- Toda escrita de dados na aplicação passa exclusivamente pelos hooks de mutação centralizados já definidos no ADR-013 - nenhum componente de UI realiza chamada de API diretamente. Esta regra já está em vigor pelo ADR-013 e é reafirmada aqui como pré-condição estrutural para este ADR.
- Nesta fase inicial, mutações que falham por perda de conectividade retornam erro tratável pela interface (nova tentativa manual pelo usuário), sem fila offline automática.
- Configurar, desde já, um **service worker básico via `vite-plugin-pwa`** para cache do *app shell* (arquivos estáticos da aplicação), garantindo que a aplicação carregue mesmo com conectividade momentaneamente indisponível, ainda que sem capacidade de operação offline de dados.
- A implementação de uma fila de mutações persistente (ex.: IndexedDB) com sincronização em segundo plano é **adiada para uma iteração futura**, a ser desenhada com base em dados reais de frequência e padrão de queda de conectividade observados nas UBSs parceiras durante a fase de validação.
- O NF005 (autosave de rascunho a cada 30 segundos para operações de entrada e dispensa em andamento) permanece como a mitigação primária de perda de trabalho nesta fase, e deve ser implementado independentemente da fila offline futura.

### Consequências

**Positivas**
- Nenhum retrabalho de camada de dados será necessário para adicionar capacidade offline completa no futuro - o ponto de extensão já existe graças à centralização via TanStack Query do ADR-013.
- Esforço de implementação nesta fase é proporcional ao estágio de validação do produto, evitando over-engineering antes de haver dados reais de uso.
- App shell cacheado via service worker desde já melhora a resiliência percebida mesmo antes da fila offline completa existir.

**Negativas / trade-offs assumidos**
- Até a implementação da fila offline futura, uma queda de conexão durante uma mutação ainda é visível ao usuário como erro, exigindo nova tentativa manual - mitigado parcialmente pelo autosave de rascunho do NF005 para os fluxos mais críticos (entrada e dispensa).
- A decisão de adiar a fila offline completa pressupõe que o time voltará a este ADR com dados reais de campo - é responsabilidade do time de produto/arquitetura garantir que essa observação de campo realmente aconteça durante o piloto, e não seja esquecida.

### Revisão

Esta decisão deve ser revisitada, com prioridade alta, assim que houver dados reais de uso das UBSs parceiras indicando:
- Frequência e duração típica de quedas de conectividade nas unidades.
- Padrões de operação concorrente que informem a estratégia de resolução de conflito necessária para uma fila offline (ex.: o mesmo lote sendo alterado localmente por dois dispositivos que sincronizam depois).

### Decisões relacionadas
- [[ADR-004|Registro de Decisões de Arquitetura I ‐ Arquitetura de Software#adr-004---estratégia-de-comunicação-entre-módulos-internos]] - Estratégia de comunicação entre módulos internos (mesmo raciocínio de proporcionalidade aplicado ao outbox pattern)
- [ADR-011](#adr-011---framework-de-front-end) - Framework de frontend (React, ecossistema de PWA)
- [ADR-012](#adr-012---estratégia-de-renderização) - Estratégia de renderização (SPA como base compatível com service worker)
- [ADR-013](#adr-013---gerenciamento-de-estado-no-cliente) - Gerenciamento de estado no cliente (centralização de mutações via TanStack Query, pré-condição estrutural desta decisão)

