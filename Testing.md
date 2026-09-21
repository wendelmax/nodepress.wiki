# Testes e evidências

## Comandos

```bash
npm test
npm run lint
npm run build
npm run validate:ui
```

## Validação Playwright

A validação sem Keycloak foi executada contra PostgreSQL em Docker e cobriu:

- instalação do primeiro administrador;
- login local por e-mail e senha;
- sessão protegida;
- 28 rotas administrativas;
- redirecionamento de `/admin/pages` para o filtro de páginas;
- redirecionamento de rotas protegidas sem sessão;
- ausência de erros de console e page errors nas telas autenticadas.

Os relatórios e screenshots usados como evidência estão no diretório `artifacts/` do repositório principal.

## Screenshots

![Dashboard](screenshots/dashboard.png)

![Login](screenshots/login.png)

![Instalação](screenshots/install.png)

Mais capturas estão em `screenshots/admin/`.
