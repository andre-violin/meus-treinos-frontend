# fit-front — Instruções para Agentes de IA

## ⚠️ Next.js 16 — Leia antes de escrever código

Esta é a versão **16** do Next.js com o **App Router**. APIs, convenções e estrutura de arquivos podem diferir do seu treinamento. Consulte `node_modules/next/dist/docs/` antes de escrever qualquer código e respeite avisos de depreciação.

---

## Stack Tecnológica

| Ferramenta      | Versão          | Uso                             |
| --------------- | --------------- | ------------------------------- |
| Next.js         | 16 (App Router) | Framework principal             |
| React           | 19              | UI                              |
| TypeScript      | 5               | Tipagem                         |
| Tailwind CSS    | 4               | Estilização                     |
| shadcn/ui       | —               | Componentes de UI               |
| BetterAuth      | 1.x             | Autenticação                    |
| Orval           | —               | Geração de funções/hooks de API |
| TanStack Query  | —               | Data fetching client-side       |
| React Hook Form | —               | Formulários                     |
| Zod             | —               | Validação de esquemas           |
| dayjs           | —               | Datas e horários                |
| pnpm            | —               | Gerenciador de pacotes          |

---

## Comandos Essenciais

```bash
pnpm dev          # servidor de desenvolvimento (NUNCA rode para verificar mudanças)
pnpm build        # build de produção
pnpm lint         # lint com ESLint
npx orval         # regenera funções e hooks de API a partir do OpenAPI spec
```

---

## Estrutura do Projeto

```
app/                        # App Router (Next.js)
  _lib/                     # Utilitários internos da app
    auth-client.ts          # Cliente BetterAuth (authClient)
    api/
      fetch-generated/      # Funções de fetch para Server Components
      rc-generated/         # Hooks TanStack Query para Client Components
      generated/            # Tipos e funções gerados pelo Orval
  globals.css               # Variáveis de tema CSS (fonte de verdade para cores)
  layout.tsx                # Layout raiz
  page.tsx                  # Página inicial
.claude/rules/              # Regras detalhadas de convenção (ver seção abaixo)
```

---

## Convenções Críticas

### TypeScript & Código Geral

- Sempre TypeScript — sem `.js` puro
- kebab-case para nomes de pastas e arquivos
- Nomes descritivos: `isLoading`, `hasError`, `userId`
- **Sem comentários** no código
- **Sem duplicação** — crie funções/componentes reutilizáveis
- Use `dayjs` para todas as datas — nunca `Date` direto ou outras libs

### Componentes React

- **Um componente por arquivo**
- Prefira componentes shadcn/ui — consulte Context7 antes de criar do zero
- Use `<Button>` de `@/components/ui/button` — **nunca `<button>` nativo**
- Formulários: React Hook Form + Zod + `@/components/ui/form`
- Imagens: sempre `<Image>` do Next.js

### Estilização

- **Proibido** cores hard-coded Tailwind: `text-white`, `bg-black`, `text-zinc-*`, etc.
- Use **sempre** as variáveis do tema definidas em [app/globals.css](app/globals.css): `text-foreground`, `bg-background`, `bg-primary`, etc.
- Se uma cor não existir no tema, adicione uma variável CSS em `globals.css` seguindo o padrão

### Data Fetching

- Priorize **Server Components** para fetching — evite transformar páginas inteiras em Client Components
- Server Components: use funções de `@/app/_lib/api/fetch-generated/index.ts`
- Client Components: use hooks de `@/app/_lib/api/rc-generated/index.ts`
- Se a função necessária não existir, rode `npx orval` para regenerar; se ainda não aparecer, **pare e avise o usuário**
- Mutations TanStack Query: use a variação **síncrona** (`mutate`, não `mutateAsync`) com `onSuccess`/`onError`

### Autenticação

- `authClient` está em `@/app/_lib/auth-client.ts`
- **Nunca** envolva chamadas a `authClient` em `try/catch` — faça destructuring do `error`:
  ```ts
  const { error } = await authClient.changePassword({...})
  ```
- **Sem middleware** para autenticação — verifique sessão na própria página com `authClient.useSession()`
- Páginas protegidas → redireciona para `/auth` se não autenticado
- Página `/auth` → redireciona para `/` se já autenticado

---

## Regras Detalhadas (`.claude/rules/`)

Estas regras estão configuradas como instruções para Claude Copilot e se aplicam automaticamente:

- [`.claude/rules/general.md`](.claude/rules/general.md) — Stack, MCPs obrigatórios
- [`.claude/rules/typescript.md`](.claude/rules/typescript.md) — Padrões TypeScript e código
- [`.claude/rules/react.md`](.claude/rules/react.md) — Componentes, formulários, estilização, autenticação
- [`.claude/rules/api.md`](.claude/rules/api.md) — Data fetching com Orval e TanStack Query

---

## MCPs Obrigatórios

- **Context7**: Use para toda consulta de documentação de bibliotecas (React, Next.js, shadcn/ui, etc.)
- **Serena**: Use para busca semântica de código e edição de símbolos
