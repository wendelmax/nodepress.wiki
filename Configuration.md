# Configuração

As variáveis disponíveis estão em [`env.example`](https://github.com/wendelmax/nodepress/blob/main/env.example).

## Essenciais

| Variável | Uso |
| --- | --- |
| `DATABASE_URL` | Conexão PostgreSQL. |
| `NEXTAUTH_SECRET` | Assinatura das sessões. Use um segredo forte em produção. |
| `NEXTAUTH_URL` | URL pública do NodePress. |
| `AUTH_MODE` | `local`, `keycloak` ou `hybrid`. |

## Integrações opcionais

- Keycloak/Navant ID: `NEXT_PUBLIC_KEYCLOAK_URL`, `AUTH_KEYCLOAK_REALM`, `AUTH_KEYCLOAK_ID`, `AUTH_KEYCLOAK_SECRET`.
- Agendamento: `CRON_SECRET`.
- Admissions: `ADMISSIONS_SVC_URL`, `TENANT_ID`, `INTERNAL_SERVICE_CLIENT_ID` e `INTERNAL_SERVICE_CLIENT_SECRET`.
- IA: configure as credenciais do provedor escolhido na área administrativa.
- Armazenamento: use o driver local ou as variáveis do storage compatível com S3.

Não versione `.env`, tokens, senhas ou secrets de clientes.

## Docker da aplicação

```bash
docker build -t nodepress .
docker run --rm --env-file .env -p 3000:3000 nodepress
```

Quando Keycloak for usado, `NEXT_PUBLIC_KEYCLOAK_URL` precisa estar disponível durante o build, pois é uma variável pública embutida no bundle.
