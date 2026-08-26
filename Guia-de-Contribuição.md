Este guia orienta a equipe a subir o ambiente, rodar os testes e evitar as armadilhas mais comuns do setup. É a referência de onboarding do monorepo (ADR-022). Os comandos listados são para o PowerShell do Windows 11. Mas podem ser facilmente traduzidos para o terminal do Linux ou Mac. Futuramente será disponibilizado um guia completo para esses ambientes.

# Windows 11 + PowerShell

## 1. Subir a stack

Pré-requisitos: Docker Desktop (com WSL2), Node.js 20+ e pnpm.

1. Copie o modelo de ambiente e preencha os valores:
```powershell
Copy-Item .env.example .env
```

   O `.env` nunca é versionado (ADR-027). Gere valores fortes para `POSTGRES_PASSWORD`, `SESSION_SECRET` e `ENCRYPTION_KEY`.

2. Instale as dependências do monorepo:
```powershell
pnpm install
```

3. Suba a stack completa (Postgres, API e frontend):
```powershell
docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml up -d
```

4. Valide que tudo está de pé:
```powershell
docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml ps
curl.exe -s http://localhost:3000/api/v1/health
```

   Esperado: `{"status":"ok","checks":{"database":"up"},"timestamp":"..."}`.

   A documentação da API (OpenAPI/Swagger) fica em `http://localhost:3000/api/v1/docs`. O Swagger é servido sob o prefixo `/api/v1` (ADR-007) graças à opção `useGlobalPrefix: true` no `main.ts`. Um 404 em `http://localhost:3000/` é esperado: não existe rota na raiz; toda a API vive sob `/api/v1/`.

5. Portas publicadas:

   | Serviço | Porta no host | Porta no container |
   | --- | --- | --- |
   | API (NestJS) | 3000 | 3000 |
   | Frontend (Vite) | 5173 | 5173 |
   | Postgres | 5434 | 5432 |

   A porta do Postgres no host é **5434**, não 5432. Para rodar scripts nativos no Windows (fora do container), use `DB_HOST=localhost` e `DB_PORT=5434`. Dentro do container, a API alcança o banco via `DB_HOST=postgres` e `DB_PORT=5432`.

## 2. Rodar os testes

A estratégia de testes é definida no ADR-030, em camadas.

- **Testes unitários (camada A)**: regras de negócio do domínio, com portas de infraestrutura mockadas, sem banco nem framework web.
```powershell
cd apps\backend
pnpm test
```

- **Testes e2e via API (camada C)**: fluxos críticos chamando a API real contra o banco de teste, sem mock.
```powershell
cd apps\backend
pnpm test:e2e
```

  O e2e usa a mesma configuração de produção (prefixo `/api/v1` e Swagger) via `configureApp()` em `src/app.setup.ts`. Ele sobe o `AppModule` completo e conecta no banco real: se o banco estiver fora, o teste falha no boot, que é o comportamento desejado.

- **Testes de integração de adaptadores (camada B)**: ainda **não existem** no repositório. São obrigatórios (ADR-030) quando a primeira migration multi-tenant com RLS entrar. Ver seção 4.

Regra de obrigatoriedade (ADR-030), aplicada em revisão de código:

- Todo caso de uso novo exige teste unitário antes do merge.
- Toda mudança em política de RLS ou em lógica de bloqueio de concorrência de estoque exige teste de integração antes do merge, sem exceção.
- Todo requisito funcional Essencial deve ter ao menos um teste e2e do caminho feliz antes do primeiro piloto real.

## 3. Pegadinhas de porta e ambiente

- **`localhost` vs `127.0.0.1`**: no Windows, `localhost` pode resolver para `::1` (IPv6) antes de `127.0.0.1`. O Docker Desktop usa o `wslrelay` para publicar portas, e ele pode escutar em `::1`. Se um teste via `localhost` se comportar de forma estranha, teste com `127.0.0.1` explícito. Para checar quem está escutando:
```powershell
netstat -ano | findstr :3000
```

  Se houver mais de um PID escutando na mesma porta, identifique os processos com `Get-Process -Id <PID>` e encerre o que não for o container.

- **Processo órfão segurando a porta**: se a API não responder mesmo com o container `Up`, pode haver um processo Node nativo antigo (de um `pnpm dev` anterior) segurando a porta 3000. Confira com o `netstat` acima e encerre o processo órfão antes de subir a stack.

- **Porta do Postgres**: o compose publica o banco em `5434` no host. Scripts nativos usam `DB_PORT=5434`; dentro do container, `DB_HOST=postgres` e `DB_PORT=5432`. O `.env.example` deve refletir isso.

- **Reinício após mudar código**: o `nest start --watch` recompila sozinho no bind mount. Se algo não refletir, force com `docker compose ... restart api`. Se persistir, limpe o estado incremental do TypeScript:
```powershell
docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml exec api sh -c "rm -rf /app/apps/backend/dist /app/apps/backend/*.tsbuildinfo"
docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml restart api
```

## 4. Contrato de banco (multi-tenancy e RLS)

Este é o contrato que a equipe de banco e backend devem seguir ao criar as tabelas multi-tenant. Base: ADR-002, ADR-015 e ADR-016.

- **Contexto de tenant**: o GUC `app.municipio_id` carrega o município do usuário autenticado. Ele é aplicado por um interceptor centralizado do backend via `SET LOCAL` no início de cada transação. **O nome do GUC é fixo**: qualquer código que leia ou escreva em tabela multi-tenant depende dele.

- **Formato da política de RLS**: as políticas devem usar `NULLIF` para tratar o GUC ausente. No PostgreSQL 18, `current_setting('app.municipio_id', true)` retorna string vazia (`''`) quando o GUC não foi setado, e `''::uuid` estoura com erro de cast. O padrão correto:
```sql
CREATE POLICY medicamento_policy ON public.medicamento
USING (municipio_id = NULLIF(current_setting('app.municipio_id', true), '')::uuid)
WITH CHECK (municipio_id = NULLIF(current_setting('app.municipio_id', true), '')::uuid);
```

  Com o `NULLIF`, ausência de contexto vira `NULL` e a query retorna 0 linhas (fail-closed), em vez de derrubar com erro.

- **Superuser ignora RLS (crítico)**: a imagem oficial do Postgres cria `POSTGRES_USER` como **superuser**, e superuser ignora RLS sempre, mesmo com `FORCE ROW LEVEL SECURITY`. No ambiente de dev atual, a API conectando como `POSTGRES_USER` **não está exercitando RLS**. Em produção, a API deve conectar com uma role dedicada de DML (não-dona das tabelas, ex.: `farmaubs_app`), e as migrations devem incluir os `GRANT`s para essa role. Sem essa separação, o isolamento multi-tenant não é garantido pelo banco.

- **Gatilho para criar interceptor, role e teste de integração**: quando a primeira migration com tabela multi-tenant e política RLS entrar, é obrigatório (ADR-030):

  1. Criar a role de aplicação `farmaubs_app` e ajustar o compose para a API conectar com ela.
  2. Implementar o interceptor centralizado que aplica `SET LOCAL app.municipio_id` por transação.
  3. Recriar o harness de teste de integração (banco efêmero + role de DML) e o teste obrigatório de RLS, que tenta ler/escrever dados de outro `municipio_id` e verifica o bloqueio.

  O harness de integração foi removido do repositório nesta fase por não haver ainda adaptadores reais para testar; ele será recriado junto com a primeira migration RLS.