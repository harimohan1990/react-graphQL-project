# react-graphQL-project


graphql-crud-app/
│
├── client/                         # React Frontend
│   ├── public/
│   │   └── index.html
│   │
│   ├── src/
│   │   ├── apollo/                 # Apollo client setup
│   │   │   └── client.ts
│   │   │
│   │   ├── graphql/                # GraphQL operations
│   │   │   ├── queries/
│   │   │   │   └── user.queries.ts
│   │   │   └── mutations/
│   │   │       └── user.mutations.ts
│   │   │
│   │   ├── components/
│   │   │   ├── UserForm.tsx
│   │   │   ├── UserList.tsx
│   │   │   └── UserItem.tsx
│   │   │
│   │   ├── pages/                  # Page-level components
│   │   │   └── UsersPage.tsx
│   │   │
│   │   ├── types/                  # TypeScript types
│   │   │   └── user.types.ts
│   │   │
│   │   ├── hooks/                  # Custom hooks
│   │   │   └── useUsers.ts
│   │   │
│   │   ├── styles/
│   │   │   └── global.css
│   │   │
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── package.json
│   └── tsconfig.json
│
├── server/                         # GraphQL Backend
│   ├── prisma/
│   │   └── schema.prisma
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── db.ts
│   │   │
│   │   ├── graphql/
│   │   │   ├── typeDefs/
│   │   │   │   └── user.typeDefs.ts
│   │   │   ├── resolvers/
│   │   │   │   └── user.resolvers.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── modules/
│   │   │   └── user/
│   │   │       ├── user.service.ts
│   │   │       └── user.controller.ts
│   │   │
│   │   ├── utils/
│   │   │   └── logger.ts
│   │   │
│   │   └── index.ts
│   │
│   ├── .env
│   └── package.json
│
├── docker-compose.yml
└── README.md
