pet app
# Super App Pet – MVP

Estrutura inicial para o marketplace pet com backend Node/Prisma, painel web em React e app mobile (Expo) para o tutor.

## Backend (Node + TypeScript + Prisma)

- Código em `backend/`
- Principais scripts:
  - `npm run dev` (ts-node-dev)
  - `npm run build`
  - `npm run prisma:migrate`
- Configuração do banco via variável `DATABASE_URL` (PostgreSQL)
- Prisma schema em `backend/prisma/schema.prisma` e SQL em `backend/prisma/migrations/000_init/migration.sql`

### Endpoints resumidos

- Autenticação: `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/me`
- Pets: CRUD em `/pets`
- Parceiros: `/partners`
- Produtos: `/products`
- Serviços: `/services`
- Pedidos: `/orders`
- Agendamentos: `/appointments`
- Avaliações: `/reviews`
- Admin: `/admin/*`

### Rodando backend localmente

1. `cd backend`
2. `npm install`
3. Configure `.env` com:
   - `DATABASE_URL`
   - `JWT_SECRET`
   - `JWT_REFRESH_SECRET`
4. `npm run prisma:migrate` para criar o schema
5. `npm run dev` para iniciar em `http://localhost:3000`

## Web (React + Vite)

- Código em `web/`
- Scripts:
  1. `cd web`
  2. `npm install`
  3. `npm run dev`

Consome a API do backend para login, listagem de produtos, serviços e telas de admin/parceiro básicas.

## Mobile (Expo + React Native)

- Código em `mobile/`
- Scripts:
  1. `cd mobile`
  2. `npm install`
  3. `npm run start`

Telas iniciais de login, home, listagem de produtos/serviços e atalhos de agendamento/checkout.

## Coleção de chamadas

Exemplos de requisições no arquivo `backend/api.http` para uso com extensões REST Client ou Hoppscotch.
