# DEV.MD

## Visão Geral

Desenvolva um app completo chamado **LinkINK** usando **Next.js** com backend integrado via **API Routes**. O banco de dados é **MongoDB** (Mongoose). Autenticação via **Google OAuth** com **NextAuth.js**. As variáveis de ambiente já estão configuradas no `.env` do projeto.

O app tem duas faces:
1. **Página Pública** — acessível por qualquer visitante via `/u/[username]`
2. **Painel Admin** — acessível apenas pelo dono autenticado via `/dashboard`

---

## Stack Técnica

- **Framework**: Next.js com App Router
- **Linguagem**: TypeScript
- **Banco de dados**: MongoDB via Mongoose
- **Autenticação**: NextAuth.js com Google Provider
- **Estilização**: Tailwind CSS
- **Upload de arquivos**: Next.js API Route com `formidable` + armazenamento local em `/public/uploads` (ou Cloudinary se disponível)
- **Validação**: Zod
- **Estado global**: React Context ou Zustand (para plano do usuário)

---

## Variáveis de Ambiente

As variáveis já existem no `.env`. O app deve consumi-las da seguinte forma:

```env
# MongoDB
DB_URI=...           # URI de conexão ao MongoDB Atlas ou local

# NextAuth
NEXTAUTH_URL=...          # URL base do app (ex: http://localhost:3000)
NEXTAUTH_SECRET=...       # Secret para JWT do NextAuth

# Google OAuth
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

---

## Estrutura de Pastas

```
/
├── app/
│   ├── layout.tsx                   # Layout raiz com SessionProvider
│   ├── page.tsx                     # Landing page (redireciona se autenticado)
│   ├── auth/
│   │   └── signin/page.tsx          # Página de login com botão Google
│   ├── dashboard/
│   │   ├── layout.tsx               # Layout do dashboard (protegido)
│   │   └── page.tsx                 # Painel admin principal
│   └── u/
│       └── [username]/
│           └── page.tsx             # Página pública do usuário
├── components/
│   ├── dashboard/
│   │   ├── ProfileSection.tsx
│   │   ├── LinksSection.tsx
│   │   ├── FaqSection.tsx           # PRO
│   │   ├── GallerySection.tsx       # PRO
│   │   └── AudioSection.tsx         # PRO
│   └── public/
│       ├── PublicProfile.tsx
│       ├── PublicLinks.tsx
│       ├── PublicFaq.tsx
│       ├── PublicGallery.tsx
│       └── PublicAudio.tsx
├── lib/
│   ├── mongoose.ts                  # Conexão singleton com MongoDB
│   ├── authOptions.ts               # Configuração do NextAuth
│   └── validators.ts                # Schemas Zod
├── models/
│   ├── User.ts                      # Model de usuário
│   └── Page.ts                      # Model da página de links
├── app/api/
│   ├── auth/[...nextauth]/route.ts  # Handler NextAuth
│   ├── page/
│   │   ├── route.ts                 # GET + PUT da página do usuário autenticado
│   │   └── upload/route.ts          # POST upload de arquivos (perfil, capa, galeria, audio)
│   └── public/
│       └── [username]/route.ts      # GET público da página por username
└── middleware.ts                    # Proteção de rotas /dashboard
```

---

## Models (MongoDB / Mongoose)

### `models/User.ts`

```typescript
import mongoose, { Schema, Document } from 'mongoose'

export interface IUser extends Document {
  name: string
  email: string
  image?: string
  username: string        // slug único, gerado no primeiro login (ex: nome.sobrenome123)
  plan: 'free' | 'pro'   // todos começam como 'free'
  createdAt: Date
}

const UserSchema = new Schema<IUser>({
  name:      { type: String, required: true },
  email:     { type: String, required: true, unique: true },
  image:     { type: String },
  username:  { type: String, required: true, unique: true },
  plan:      { type: String, enum: ['free', 'pro'], default: 'free' },
  createdAt: { type: Date, default: Date.now },
})

export default mongoose.models.User || mongoose.model<IUser>('User', UserSchema)
```

### `models/Page.ts`

```typescript
import mongoose, { Schema, Document } from 'mongoose'

export interface ILink {
  type: 'instagram' | 'tiktok' | 'youtube' | 'whatsapp' | 'maps' | 'waze' | 'custom'
  label: string
  url: string
  active: boolean
}

export interface IFaqItem {
  question: string
  answer: string
}

export interface IGalleryImage {
  url: string
  caption?: string
}

export interface IPage extends Document {
  userId: mongoose.Types.ObjectId
  username: string

  // FREE
  profilePhoto?: string      // caminho do arquivo
  coverPhoto?: string        // caminho do arquivo
  displayName: string
  bio?: string
  location?: string
  links: ILink[]

  // PRO
  faq: IFaqItem[]
  gallery: IGalleryImage[]
  audioUrl?: string
  audioTitle?: string

  updatedAt: Date
}

const PageSchema = new Schema<IPage>({
  userId:      { type: Schema.Types.ObjectId, ref: 'User', required: true, unique: true },
  username:    { type: String, required: true, unique: true },
  displayName: { type: String, required: true },
  bio:         { type: String, maxlength: 160 },
  location:    { type: String },
  profilePhoto:{ type: String },
  coverPhoto:  { type: String },
  links: [{
    type:   { type: String, enum: ['instagram','tiktok','youtube','whatsapp','maps','waze','custom'] },
    label:  { type: String },
    url:    { type: String },
    active: { type: Boolean, default: true },
  }],
  faq: [{
    question: { type: String },
    answer:   { type: String },
  }],
  gallery: [{
    url:     { type: String },
    caption: { type: String },
  }],
  audioUrl:   { type: String },
  audioTitle: { type: String },
  updatedAt:  { type: Date, default: Date.now },
})

export default mongoose.models.Page || mongoose.model<IPage>('Page', PageSchema)
```

---

## Autenticação — NextAuth.js

### `lib/authOptions.ts`

```typescript
import GoogleProvider from 'next-auth/providers/google'
import { MongoDBAdapter } from '@next-auth/mongodb-adapter'
import clientPromise from './mongoClient'   // promise de conexão para o adapter
import User from '@/models/User'
import dbConnect from './mongoose'

export const authOptions = {
  adapter: MongoDBAdapter(clientPromise),
  providers: [
    GoogleProvider({
      clientId:     process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    async signIn({ user, account, profile }) {
      await dbConnect()

      let existingUser = await User.findOne({ email: user.email })

      if (!existingUser) {
        // Gerar username único a partir do nome
        const base = user.name!
          .toLowerCase()
          .replace(/\s+/g, '.')
          .replace(/[^a-z0-9.]/g, '')
        const username = `${base}${Math.floor(Math.random() * 1000)}`

        existingUser = await User.create({
          name:     user.name,
          email:    user.email,
          image:    user.image,
          username,
          plan:     'free',
        })

        // Criar página vazia para o usuário
        const Page = (await import('@/models/Page')).default
        await Page.create({
          userId:      existingUser._id,
          username:    existingUser.username,
          displayName: existingUser.name,
        })
      }
      return true
    },

    async session({ session, token }) {
      await dbConnect()
      const dbUser = await User.findOne({ email: session.user?.email })
      if (dbUser) {
        session.user.id       = dbUser._id.toString()
        session.user.username = dbUser.username
        session.user.plan     = dbUser.plan
      }
      return session
    },
  },
  pages: {
    signIn: '/auth/signin',
  },
  secret: process.env.NEXTAUTH_SECRET,
}
```

> **Nota**: Estender o tipo `Session` via `next-auth.d.ts` para incluir `id`, `username` e `plan`.

---

## API Routes

### `GET/PUT /api/page` — Página do usuário autenticado

```
GET  → retorna a Page do usuário logado
PUT  → atualiza a Page com o body JSON enviado
      valida com Zod antes de salvar
      verifica plan antes de salvar campos PRO (faq, gallery, audioUrl)
```

### `POST /api/page/upload` — Upload de arquivos

```
Aceita multipart/form-data
Campo obrigatório: "type" = "profile" | "cover" | "gallery" | "audio"

- profile  → salva em /public/uploads/[userId]/profile.[ext]
- cover    → salva em /public/uploads/[userId]/cover.[ext]
- gallery  → salva em /public/uploads/[userId]/gallery/[timestamp].[ext] (PRO)
- audio    → salva em /public/uploads/[userId]/audio.[ext]              (PRO)

Verifica plan do usuário para gallery e audio.
Retorna { url: "/uploads/..." }
```

### `GET /api/public/[username]` — Página pública

```
Não requer autenticação.
Busca User por username → busca Page correspondente.
Retorna os dados públicos da Page.
Se plan = 'free', retorna sem faq, gallery e audioUrl mesmo que existam.
```

---

## Middleware de Proteção

### `middleware.ts`

```typescript
export { default } from 'next-auth/middleware'

export const config = {
  matcher: ['/dashboard/:path*'],
}
```

---

## Telas

### `/auth/signin` — Login

- Página centralizada com logo LinkCard
- Botão único: `Entrar com Google` (usando `signIn('google')`)
- Texto de suporte: *"Sua página de links em segundos."*
- Após login bem-sucedido → redirecionar para `/dashboard`

---

### `/dashboard` — Painel Admin

Layout com **duas abas** no topo:

#### Aba 1: `Editar Página`

Formulário completo dividido em seções. Cada seção é um card colapsável.

**[FREE] Seção: Perfil**
- Upload de foto de perfil (circular, clique para trocar)
- Upload de foto de capa (banner)
- Campo: `Nome de exibição`
- Campo: `Bio` (textarea, max 160 chars)
- Campo: `Localização`
- Botão `Salvar alterações`

**[FREE] Seção: Links**
- Lista de botões de link já adicionados (com drag handle para reordenar)
- Cada item: ícone da rede + label editável + URL + toggle ativo + botão remover
- Botão `+ Adicionar link` → abre modal com opções:
  - Instagram, TikTok, YouTube, WhatsApp, Google Maps, Waze
  - Ao selecionar: preenche ícone e label automaticamente, usuário insere só a URL/número

**[PRO] Seção: FAQ**
- Se `plan === 'free'`: exibir card bloqueado com cadeado e botão `Fazer upgrade`
- Se `plan === 'pro'`: lista de perguntas/respostas
  - Cada item: input pergunta + textarea resposta + botão remover
  - Botão `+ Adicionar pergunta`

**[PRO] Seção: Galeria de Fotos**
- Se `plan === 'free'`: card bloqueado
- Se `plan === 'pro'`: grid de miniaturas com upload múltiplo
  - Cada imagem: preview + botão remover
  - Botão `+ Adicionar fotos`

**[PRO] Seção: Áudio**
- Se `plan === 'free'`: card bloqueado
- Se `plan === 'pro'`:
  - Upload de arquivo de áudio (mp3, wav, ogg, max 20MB)
  - Campo: `Título do áudio`
  - Player de preview do áudio após upload
  - Botão para remover áudio

#### Aba 2: `Preview da Página`

- Renderiza um iframe ou componente que simula a página pública
- Frame de smartphone centralizado na tela
- Exibe o link público: `{NEXTAUTH_URL}/u/{username}` com botão copiar
- Botão `Abrir página pública` (abre em nova aba)

---

### `/u/[username]` — Página Pública

**Renderização server-side** (`generateMetadata` + `page.tsx` com `async`).

Estrutura visual de cima para baixo:

```
┌─────────────────────────────────────────┐
│         FOTO DE CAPA (banner)           │
│   ┌──────┐                              │
│   │ FOTO │  Nome de Exibição            │
│   │ PERF │  Bio                         │
│   └──────┘  📍 Localização              │
└─────────────────────────────────────────┘

[  Instagram  ]   [  TikTok  ]   [  YouTube  ]
[  WhatsApp   ]   [  Maps    ]   [  Waze     ]

--- se PRO e tiver conteúdo ---

FAQ
▼ Pergunta 1
  Resposta 1

Galeria
[img] [img] [img] [img]

Áudio
▶ Título do áudio
[player nativo HTML5]

────────────────────────────────────────
Criado com LinkCard
```

- Links devem abrir com `target="_blank"` e prefixo correto:
  - WhatsApp: `https://wa.me/{numero}`
  - Instagram: `https://instagram.com/{handle}`
  - TikTok: `https://tiktok.com/@{handle}`
  - YouTube: `https://youtube.com/@{handle}` ou URL completa
  - Maps/Waze: URL completa fornecida pelo usuário
- Se o usuário não existir → retornar página 404 customizada
- **Meta tags OG** geradas dinamicamente com nome, bio e foto de perfil

---

## Regras de Negócio

| Regra | Detalhe |
|---|---|
| Todo usuário inicia como `free` | Definido no callback `signIn` do NextAuth |
| Username único | Gerado no primeiro login, pode ser editado em configurações (validar unicidade) |
| Upload PRO gate | API de upload recusa `gallery` e `audio` se `plan === 'free'` |
| FAQ PRO gate | API recusa salvar `faq` se `plan === 'free'` |
| Página pública sempre acessível | Mesmo sem login, a rota `/u/[username]` é pública |
| Campos PRO não aparecem na página pública se free | Mesmo que haja dados no banco (de uma downgrade), não exibir |
| Limite de links free | Máximo de **8 links** no plano free |
| Máximo de fotos na galeria | Máximo de **12 fotos** no plano pro |
| Tamanho máximo de áudio | 20MB |

---

## Validação (Zod)

Criar em `lib/validators.ts`:

```typescript
import { z } from 'zod'

export const LinkSchema = z.object({
  type:   z.enum(['instagram','tiktok','youtube','whatsapp','maps','waze','custom']),
  label:  z.string().min(1).max(50),
  url:    z.string().url(),
  active: z.boolean(),
})

export const FaqItemSchema = z.object({
  question: z.string().min(1).max(200),
  answer:   z.string().min(1).max(1000),
})

export const PageUpdateSchema = z.object({
  displayName:  z.string().min(1).max(80).optional(),
  bio:          z.string().max(160).optional(),
  location:     z.string().max(100).optional(),
  links:        z.array(LinkSchema).max(8).optional(),
  faq:          z.array(FaqItemSchema).optional(),   // validar plan no handler
  audioTitle:   z.string().max(100).optional(),
})
```

---

## Detalhes de Implementação Importantes

1. **Conexão MongoDB singleton**: usar padrão de cache global em `lib/mongoose.ts` para evitar múltiplas conexões em dev com HMR.

2. **Session type extension**: criar `types/next-auth.d.ts` com:
   ```typescript
   declare module 'next-auth' {
     interface Session {
       user: {
         id: string
         username: string
         plan: 'free' | 'pro'
         name?: string | null
         email?: string | null
         image?: string | null
       }
     }
   }
   ```

3. **Upload de arquivos**: usar a API Route com `formidable`. Criar pasta `/public/uploads` se não existir. Em produção, considerar substituir por Cloudinary ou S3 (deixar comentário no código indicando o ponto de troca).

4. **Reordenação de links**: implementar drag-and-drop com `@dnd-kit/core` + `@dnd-kit/sortable`.

5. **Player de áudio**: usar elemento `<audio controls>` nativo do HTML5 com Tailwind para estilização customizada.

6. **Galeria**: grid responsivo com lightbox simples ao clicar (sem lib externa — implementar com modal React).

7. **OG Tags da página pública**: usar `generateMetadata` do Next.js App Router com os dados do usuário.

8. **Favicon dinâmico**: não obrigatório, mas se possível usar a foto de perfil do usuário como og:image.

---

## Pacotes a Instalar

```bash
npm install next-auth @next-auth/mongodb-adapter mongoose zod formidable @dnd-kit/core @dnd-kit/sortable
npm install -D @types/formidable
```

---

## Ordem de Desenvolvimento Sugerida

1. `lib/mongoose.ts` — conexão com DB
2. `models/User.ts` + `models/Page.ts` — schemas
3. `lib/authOptions.ts` + `app/api/auth/[...nextauth]/route.ts` — autenticação Google
4. `middleware.ts` — proteção de rotas
5. `app/auth/signin/page.tsx` — tela de login
6. `app/api/page/route.ts` — GET/PUT da página
7. `app/api/page/upload/route.ts` — upload de arquivos
8. `app/api/public/[username]/route.ts` — API pública
9. `app/dashboard/page.tsx` + componentes de edição — painel admin
10. `app/u/[username]/page.tsx` — página pública
11. Testes de fluxo completo: login → editar → visualizar página pública

---

*Este documento descreve completamente a arquitetura e implementação do app LinkCard para ser desenvolvido pelo Gemini CLI. Seguir a ordem de desenvolvimento sugerida e implementar cada módulo com TypeScript estrito.*