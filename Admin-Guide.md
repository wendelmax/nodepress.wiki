# Guia do painel administrativo

O painel fica em `/admin` e exige uma sessão autenticada.

## Conteúdo

- **Posts**: crie rascunhos, publique, agende, revise e mova itens para a lixeira.
- **Páginas**: são gerenciadas pelo mesmo editor de conteúdo com o tipo `page`.
- **Mídia**: faça upload e gerencie arquivos conforme o driver de armazenamento configurado.
- **Categorias e tags**: organize o conteúdo e mantenha slugs consistentes.
- **Comentários**: revise e altere o status de moderação.

## Estrutura do site

- **Menus**: monte a navegação pública.
- **Temas**: selecione e configure o tema ativo.
- **Plugins**: habilite extensões registradas.
- **SEO**: configure título, descrição, Open Graph, sitemap e robots.
- **Analytics**: acompanhe visitantes e visualizações internas; GA4 é opcional.

## Usuários

Administradores podem criar contas e atualizar permissões. O perfil próprio pode ser editado pelo usuário autenticado. Operações sobre outros usuários exigem autorização administrativa.

## Formulários e leads

Crie formulários em `/admin/forms`, acompanhe submissões em `/admin/leads` e exporte os dados conforme as permissões do ambiente.
