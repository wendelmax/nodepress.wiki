# Primeiros passos

## Requisitos

- Node.js 20 ou superior.
- npm 10 ou superior.
- PostgreSQL 14 ou superior.
- Keycloak é opcional.

## Execução local

```bash
git clone https://github.com/wendelmax/nodepress.git
cd nodepress
npm ci --legacy-peer-deps
cp env.example .env
npx prisma generate
npm run dev
```

No PowerShell, use `Copy-Item env.example .env` no lugar de `cp`.

Abra http://localhost:3000. Sem `DATABASE_URL`, o assistente `/setup-config` orienta a configuração. Depois, `/admin/install` cria o primeiro administrador.

## PostgreSQL com Docker

```bash
docker run -d --name postgres-nodepress \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=nodepress \
  -p 5432:5432 postgres:16
```

No `.env`:

```env
DATABASE_URL="postgresql://admin:admin123@localhost:5432/nodepress?schema=public"
AUTH_MODE="local"
NEXTAUTH_SECRET="troque-por-um-segredo-forte"
NEXTAUTH_URL="http://localhost:3000"
```

## Verificação rápida

```bash
npm test
npm run lint
npm run build
npm run validate:ui
```

`validate:ui` pressupõe um servidor em `http://localhost:3000` e salva os relatórios em `artifacts/`.
