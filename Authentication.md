# Autenticação

O NodePress funciona sem Keycloak. O provedor é selecionado por `AUTH_MODE`.

## Modo local

```env
AUTH_MODE="local"
```

O login aceita usuário ou e-mail e senha. As senhas são armazenadas com bcrypt. O instalador exige uma senha local de pelo menos oito caracteres.

## Modo Keycloak

```env
AUTH_MODE="keycloak"
```

O login usa somente Navant ID/Keycloak. A configuração precisa conter URL, realm, client ID e secret. O campo de senha local não aparece.

## Modo híbrido

```env
AUTH_MODE="hybrid"
```

Disponibiliza login local e Keycloak. Usuários federados são associados primeiro por `keycloakSub` e, como fallback, por e-mail.

## Migração e associação

O comando é não destrutivo e permite simular a operação:

```bash
npm run auth:migrate-keycloak -- --list
npm run auth:migrate-keycloak -- --email=admin@example.com --sub=keycloak-sub --dry-run
npm run auth:migrate-keycloak -- --email=admin@example.com --sub=keycloak-sub
```

O vínculo não altera a senha local nem remove usuários. Faça backup do banco antes de alterações de produção.

## Segurança operacional

- Use `NEXTAUTH_SECRET` forte e diferente por ambiente.
- Nunca publique secrets no repositório.
- Restrinja as rotas administrativas e o endpoint de cron ao ambiente necessário.
- Revise as permissões do usuário antes de habilitar integrações externas.
