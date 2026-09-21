# Deploy e operação

## Build e execução

```bash
npm ci --legacy-peer-deps
npx prisma generate
npm run build
npm run start
```

Ou use a imagem Docker:

```bash
docker build -t nodepress .
docker run --rm --env-file .env -p 3000:3000 nodepress
```

## Checklist de produção

- PostgreSQL persistente e com backup configurado.
- `NEXTAUTH_SECRET` forte e exclusivo.
- `NEXTAUTH_URL` apontando para o domínio público.
- `AUTH_MODE` escolhido explicitamente.
- TLS e proxy reverso configurados.
- Secrets fornecidos pelo gerenciador de secrets da plataforma.
- `CRON_SECRET` definido quando houver posts agendados.
- Storage de mídia persistente.
- Logs e monitoramento da aplicação e do banco.

## Atualizações

1. Faça backup do banco e da mídia.
2. Valide o build em staging.
3. Revise alterações em `prisma/schema.prisma`.
4. Execute os testes.
5. Publique a nova imagem/app.
6. Confirme login, painel, APIs e publicação agendada.

Não use `db push --accept-data-loss` em produção sem backup e revisão explícita.
