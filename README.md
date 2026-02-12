# Educa SaaS White-Label (multi-tenant)

Monorepo com:
- apps/web: Next.js (frontend moderno)
- apps/api: NestJS (API + Swagger)
- apps/worker: BullMQ worker (processos assíncronos)
- packages/db: Prisma (PostgreSQL)
- packages/shared: DTOs/validações compartilhadas

Inclui modo demo + seed (duas escolas, cursos, preços, promoções, pedidos e webhook idempotente).

## Requisitos
- Node.js 20+
- pnpm 9+
- Docker (recomendado para Postgres/Redis)

## Quickstart (local)
1) Copie variáveis de ambiente:
```bash
cp .env.example .env
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
cp apps/worker/.env.example apps/worker/.env
```

2) Suba infra:
```bash
docker compose up -d
```

3) Instale dependências e gere Prisma:
```bash
pnpm i
pnpm db:generate
pnpm db:migrate
pnpm db:seed
```

4) Rode tudo:
```bash
pnpm dev
```

Acesse:
- Web: http://localhost:3000
- API/Swagger: http://localhost:4000/api/docs

## Modo demo (pagamentos)
- Checkout é redirecionado para uma rota do web que simula aprovação/recusa.
- Webhook é chamado pelo próprio demo checkout com assinatura HMAC (mock) e idempotência.

## Deploy (produção)
Ver instruções em docs/deploy.md
