## TypeORM — ADR-016, ADR-022

As migrations do FarmaUBS são gerenciadas pelo TypeORM e vivem **dentro do backend**, em `/apps/backend`, conforme ADR-022 (o banco é parte do adaptador de repositório, não um artefato separado). A estrutura segue a arquitetura hexagonal do ADR-003: migrations e entities ficam em `infrastructure/persistence/` de cada módulo de domínio.
```
apps/backend/src/
├── database/
│   └── data-source.ts              # DataSource da CLI (bootstrap — não é domínio)
└── modules/
    └── <modulo>/
        └── infrastructure/
            └── persistence/
                ├── entities/       # entities TypeORM do módulo
                └── migrations/     # migrations do módulo
```

### Pré-requisitos

1. Stack de pé: `docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml up -d`
2. `.env` criado a partir do `.env.example` (ADR-027), com `DB_HOST`/`DB_PORT` coerentes com o contexto de conexão (host vs. container)
3. Dependências instaladas: `pnpm install` na raiz

### Scripts disponíveis

| Script | Comando | Uso |
|---|---|---|
| `migration:create` | `pnpm --filter @farmaubs/backend migration:create <caminho>` | Cria arquivo vazio com `up`/`down` para preencher à mão |
| `migration:generate` | `pnpm --filter @farmaubs/backend migration:generate <caminho>` | Gera migration pelo diff entre entities e banco |
| `migration:run` | `pnpm --filter @farmaubs/backend migration:run` | Aplica migrations pendentes em ordem |
| `migration:revert` | `pnpm --filter @farmaubs/backend migration:revert` | Reverte a última migration aplicada (**somente em dev**) |

Todos os scripts apontam para `src/database/data-source.ts` via o binário `typeorm-ts-node-commonjs` (CommonJS), que transpila os arquivos `.ts` em runtime — não é necessário build prévio.

### Convenção de nomenclatura

- Migrations são nomeadas pelo TypeORM como `{timestamp}-Descricao.ts` (ex.: `1735000000000-CreateMunicipios.ts`). Em criação manual, use o prefixo de timestamp e descrição curta em PascalCase descrevendo a mudança.
- Nomes de tabelas e colunas em `snake_case`, timestamps `TIMESTAMPTZ` em UTC, PK `UUID` com `default uuidv7()` (PostgreSQL 18).
- Uma migration por mudança atômica. Migrations são **imutáveis após o merge** — qualquer alteração de schema exige nova migration (forward-only em produção). `migration:revert` é exclusivamente para conveniência local.

### Criando uma migration

**Via `migration:create`** (recomendado quando o schema envolve SQL nativo — CHECK, índices compostos, seeds, RLS):
```powershell
pnpm --filter @farmaubs/backend migration:create src/modules/acesso/infrastructure/persistence/migrations/CreateMunicipios
```

**Via `migration:generate`** (diff entre entities e banco):
```powershell
pnpm --filter @farmaubs/backend migration:generate src/modules/acesso/infrastructure/persistence/migrations/CreateMunicipios
```

Regras para o `generate`:
- Exige banco de pé e entities TypeORM definidas; gera arquivo `.ts` que **deve ser revisado manualmente** antes do merge — o diff automático frequentemente omite ou reordena DDL que o TypeORM não abstrai.
- DDL não abstraído (políticas de RLS, grants, índices avançados) deve ser adicionado via `queryRunner.query()` com SQL nativo dentro da própria migration.

### Padrões obrigatórios nas migrations

- **PK**: `id UUID PRIMARY KEY DEFAULT uuidv7()` — o `uuidv7()` exige PostgreSQL 18; nunca use `gen_random_uuid()` em schema novo.
- **Escopo de tenant (ADR-016)**: toda tabela multi-tenant nasce com `municipio_id UUID NOT NULL` indexado, mesmo antes das políticas de RLS (AC-02) serem anexadas. Tabelas de catálogo global (`perfis`, `municipios`) ficam fora de escopo.
- **Segredos nunca em plaintext**: sessões e tokens de redefinição persistem apenas hash SHA-256 do token bruto; segredo TOTP como texto cifrado (nunca o valor cru).
- **Seeds idempotentes**: use `ON CONFLICT (...) DO NOTHING`; reexecutar a migration não pode duplicar registros.
- **Migrações em transação**: o TypeORM executa cada migration em transação por padrão — não abra transação manualmente dentro de `up`/`down` (exceto para operações que proíbem transação, ex.: `CREATE INDEX CONCURRENTLY`, que devem ser evitadas nesta fase).

### Validando

1. `pnpm --filter @farmaubs/backend migration:run` — com zero migrations pendentes, a saída "No migrations are pending" confirma que DataSource, `.env` e scripts estão íntegros.
2. `pnpm build` na raiz — garante que o monorepo segue compilando.
3. Após qualquer mudança de schema, os testes de integração de schema (ADR-030, camada B) devem rodar verdes em banco efêmero.

### Revisão e qualidade (ADR-030)

- Toda migration entra por **PR com review** — nunca push direto na `main`.
- O revisor deve conferir: conformidade com ADR-016 (escopo indexado, UUID v7, `snake_case`), idempotência de seeds, ausência de segredo em plaintext e a regra forward-only.
- Mudanças em política de RLS exigem o **teste de integração de RLS obrigatório** do ADR-030 antes do merge.