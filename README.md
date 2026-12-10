# FFB Storage

Sistema de catálogo público e controle administrativo de estoque.

## Stack
- Vite + React + TypeScript
- Tailwind CSS v4
- Supabase Auth + PostgreSQL + Row Level Security

## Desenvolvimento
1. Instale Node.js 20.19+ ou 22.12+.
2. Execute `npm install`.
3. Copie `.env.example` para `.env.local` e preencha URL e chave publicável do projeto Supabase.
4. Execute o SQL de `supabase/schema.sql` no SQL Editor do Supabase.
5. Crie o usuário administrador em Authentication > Users e cadastre o UUID dele na tabela admin_users, usando o comando SQL comentado no final do schema.
6. Execute `npm run dev`.

Sem credenciais Supabase, a interface abre com dados demonstrativos; gravações e autenticação exigem a configuração do projeto real.
