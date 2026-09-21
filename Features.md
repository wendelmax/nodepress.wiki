# Funcionalidades

- Posts e páginas com rascunho, publicação, agendamento e lixeira.
- Histórico de revisões e restauração.
- Editor visual com Puck e editor de blocos.
- Categorias, tags, comentários e menus.
- Tipos de post personalizados e campos no estilo ACF.
- Formulários, leads e exportação CSV.
- SEO, Open Graph, sitemap, robots.txt e GA4 opcional.
- Analytics interno de visitantes e visualizações.
- Temas e plugins baseados em hooks (`addAction` e `addFilter`).
- Armazenamento local ou compatível com S3, R2, MinIO e Spaces.
- Assistente de IA com OpenAI, Anthropic, Gemini, Ollama e endpoints compatíveis.
- Importação e exportação em JSON.
- Integração opcional com Admissions.
- Interface administrativa em inglês e português do Brasil.
- Autenticação local, Keycloak/Navant ID ou híbrida.

## Agendamento

Posts agendados são publicados pela rota `/api/cron`, protegida por `CRON_SECRET`:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" http://localhost:3000/api/cron
```
