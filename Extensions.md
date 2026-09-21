# Plugins e temas

## Plugins

Crie um plugin em `src/plugins/meu-plugin/index.tsx` e registre-o em `src/plugins/registry.ts`.

```tsx
import { HookService } from '@/services/hook.service'

HookService.addAction('admin_top_bar', () => {
  return <div>Meu plugin</div>
}, 10)
```

Use hooks para adicionar ações e filtros sem alterar o núcleo do painel.

## Temas

Crie um tema em `src/themes/meu-tema/` e registre-o em `src/themes/registry.ts`. Um tema implementa `SinglePost`, `SinglePage` e `Archive`, podendo fornecer também `NotFound`.

## Boas práticas

- Mantenha extensões isoladas do núcleo.
- Dê nomes únicos aos hooks e configurações.
- Teste com `npm test`, `npm run lint` e `npm run build`.
- Documente variáveis de ambiente e migrações exigidas pela extensão.
