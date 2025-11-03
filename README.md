# API Blog - NestJS + Prisma

API REST para um sistema de blog com usuários, autores, posts e favoritos.

## 🚀 Tecnologias

- NestJS 11
- Prisma ORM 6
- SQLite
- TypeScript

## 📦 Instalação

```bash
npm install
```

## ⚙️ Configuração

1. Configure o banco de dados no arquivo `.env`:
```env
DATABASE_URL="file:./dev.db"
```

2. Execute as migrações:
```bash
npx prisma migrate dev
```

## 🏃 Executar

```bash
# Modo desenvolvimento
npm run start:dev

# Modo produção
npm run start:prod
```

Servidor rodará em: `http://localhost:3000`

## 📊 Prisma Studio

Para visualizar e editar dados:
```bash
npx prisma studio
```

## 📚 Endpoints

### Users (Usuários)

**Criar usuário**
```bash
POST /users
Body: { "name": "João", "email": "joao@example.com" }
```

**Listar usuários**
```bash
GET /users
```

**Atualizar usuário**
```bash
PUT /users/:id
Body: { "name": "Novo Nome", "email": "novo@example.com" }
```

**Favoritar post**
```bash
POST /users/:id/favorites/:postId
```

**Listar favoritos**
```bash
GET /users/:id/favorites
```

### Authors (Autores)

**Criar autor**
```bash
POST /authors
Body: { "bio": "Escritor", "userId": 1 }
```

**Listar autores**
```bash
GET /authors
```

**Atualizar autor**
```bash
PUT /authors/:id
Body: { "bio": "Nova bio" }
```

### Posts

**Criar post**
```bash
POST /posts
Body: { "title": "Título", "content": "Conteúdo", "authorId": 1 }
```

**Listar posts**
```bash
GET /posts
GET /posts?authorId=1
GET /posts?date=2025-11-03
GET /posts?authorId=1&date=2025-11-03
```

**Atualizar post**
```bash
PUT /posts/:id
Body: { "title": "Novo título", "content": "Novo conteúdo" }
```

## 🧪 Exemplo de Teste (PowerShell)

```powershell
# Criar usuário
$timestamp = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$user = Invoke-RestMethod -Uri http://localhost:3000/users -Method Post -Body (ConvertTo-Json @{
    name = 'João Silva'
    email = "joao$timestamp@example.com"
}) -ContentType 'application/json'

# Criar autor
$author = Invoke-RestMethod -Uri http://localhost:3000/authors -Method Post -Body (ConvertTo-Json @{
    bio = 'Escritor'
    userId = $user.id
}) -ContentType 'application/json'

# Criar post
$post = Invoke-RestMethod -Uri http://localhost:3000/posts -Method Post -Body (ConvertTo-Json @{
    title = 'Meu Post'
    content = 'Conteúdo do post'
    authorId = $author.id
}) -ContentType 'application/json'

# Favoritar post
Invoke-RestMethod -Uri "http://localhost:3000/users/$($user.id)/favorites/$($post.id)" -Method Post

# Listar favoritos
Invoke-RestMethod -Uri "http://localhost:3000/users/$($user.id)/favorites" -Method Get
```

## ✅ Validações

A API possui validação automática de dados:
- Email deve ser válido
- Campos obrigatórios não podem estar vazios
- Tipos de dados são validados automaticamente
- Campos extras são rejeitados

## 📄 Licença

MIT
