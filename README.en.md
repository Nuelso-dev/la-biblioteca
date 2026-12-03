# 📚 La Biblioteca

🌐 [Clic para leer en español](README.md)

Web platform that allows library networks in Colombia to manage their catalog and branches, and lets users check book availability and request loans online.

🔗 **Website:** [la-biblioteca-ten.vercel.app](https://la-biblioteca-ten.vercel.app/)

Capstone project of the technical high school program in Database Support, Maintenance and Visualization (I.E. INEM José Félix de Restrepo, in partnership with ITM).

---

## 🧩 The problem

Many libraries in Colombia, including several in Medellín, work with outdated and poorly managed databases. This creates three challenges:

1. **Information that is hard to manage:** the data is unreliable, especially when a network has several branches.
2. **Catalog invisible online:** it is hard to know whether a book is available, at which branch, in which language and with which features. Users often have to go to the branch to find out whether the book exists.
3. **In-person loans only:** to borrow a book, users have to go to the library.

## 🎯 The goal

To develop a web platform that allows library networks in Colombia to manage their catalog and branches in a reliable database, and lets users check book availability and request loans from home, without going to the branch to find out.

## 💡 The solution

**La Biblioteca** is a website with two parts: a public catalog for readers and an admin panel for library staff.

- **Online catalog:** search and filters by category, author and year. Each book has its own page with language, publisher, pages, ISBN and cover, and shows the availability of each copy by branch and location (section and shelf).
- **Online loans:** readers request a book from home. The librarian checks that the request meets the conditions, and the reader receives an approval or rejection notification. The reader then picks up the book at the branch, can renew the loan and, if the return is late, is charged a fine.
- **Multiple branches on one platform:** each branch has its own information and location on the map.
- **Role-based admin panel** (Administrator, Librarian and Reader): management of books, copies, authors, publishers, categories, branches, users, loans, fines, reports and audit logs.

## 🛠️ Technologies

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Leaflet + OpenStreetMap |
| Backend | Node.js 20, Express 4, pg (SQL without an ORM), layered architecture |
| Database and services | Supabase: PostgreSQL 17, Auth and Storage |
| Deployment | Vercel (frontend), Railway (backend), GitHub |

## 🏗️ Architecture

![La Biblioteca architecture](docs/arquitectura.png)

- The **frontend** (Next.js, on Vercel) is the website used by readers and staff. It consumes the backend API and uses Supabase directly for login and to display book covers.
- The **backend** (Node.js and Express, on Railway) exposes a REST API at `/api`, organized in layers: `routes` → `controllers` → `services` → `repositories`. It validates each session with Supabase Auth and queries PostgreSQL with plain SQL.
- **Supabase** hosts the PostgreSQL 17 database, user authentication and book covers (`covers` bucket).
- Branch maps use **OpenStreetMap**.

## 🗃️ Relational model

![La Biblioteca relational model](docs/modelo-relacional.png)

The database has **18 tables** in PostgreSQL 17:

- **Catalog:** `libros`, `autores`, `libros_autores` (many-to-many relationship), `editoriales`, `categorias_libros` and `ejemplares` (each physical copy of a book).
- **Branches:** `bibliotecas` and `ubicaciones` (section and shelf where each copy is located).
- **Loans:** `solicitudes` → `prestamos` → `multas`.
- **Users:** `usuarios` (linked to Supabase Auth), `roles`, `favoritos` and `notificaciones`.
- **Control:** `estados` (status catalog for all entities), `auditorias` and `configuraciones`.

For clarity, the diagram shows the main columns and does not draw the relationships with `estados`: every table with an `id_estado_*` column is related to it. The database uses **triggers** to keep data consistent and **RLS policies** (Row Level Security) to protect the information.

## 👤 My role in the project

**Emmanuel Sánchez Ossa** · Developer on a team of 4. My main contribution was the logic, the database and the design.

- **Logic:** the platform's business logic.
- **Database:** design of the relational model in PostgreSQL, triggers to keep data consistent, and index optimization.
- **Design:** design of the platform.
- **Indicators dashboard:** when the school laptops could not handle building the dashboards, I proposed using Looker Studio, an online tool, and we built the dashboard with it.
- **Recognition:** ITM evaluators rated La Biblioteca as the best project at the technical level out of 4 (November 2026).

[LinkedIn](https://www.linkedin.com/in/emmanuel-sanchez-ossa) · [GitHub](https://github.com/Nuelso-dev)

## 📁 Repository structure

```
la-biblioteca/
├── frontend-biblioteca/      # Website (Next.js)
├── backend-biblioteca/       # REST API (Node.js + Express)
│   └── scripts/              # Index optimization and simulation data
├── migration_supabase.sql    # Database schema
├── docs/                     # README diagrams
├── compartir.ps1 / .cmd     # Starts everything locally (and with public tunnels)
├── detener.cmd               # Stops backend, frontend and tunnels
└── DEPLOY.md                 # Deployment guide (Vercel, Railway and Supabase)
```

## 💻 How to run it locally

**Requirements:** Node.js 20 or later, [pnpm](https://pnpm.io/installation) and a Supabase project with the database created (see [DEPLOY.md](DEPLOY.md), in Spanish).

**1. Clone the repository**

```bash
git clone https://github.com/Nuelso-dev/la-biblioteca.git
cd la-biblioteca
```

**2. Backend (API on port 3001)**

```bash
cd backend-biblioteca
pnpm install
cp .env.example .env
```

Fill in `.env` with your Supabase project details:

| Variable | Value |
|---|---|
| `PORT` | `3001` |
| `DATABASE_URL` | Supabase *pooler* connection string in Transaction mode (port 6543) |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | The project's public (anon) key |
| `CORS_ORIGIN` | `http://localhost:3000` |

```bash
pnpm dev
```

Check that it responds at [http://localhost:3001/api/health](http://localhost:3001/api/health).

**3. Frontend (website on port 3000)**

In another terminal:

```bash
cd frontend-biblioteca
pnpm install
```

Create the `.env.local` file with:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

**Windows shortcut:** with both `.env` files already created, `compartir.ps1 -Local` starts the backend and frontend on localhost. Without `-Local`, it also opens Cloudflare tunnels to share a temporary public URL (requires `cloudflared`). To stop everything, double-click `detener.cmd`.

## 🚀 Deployment

The steps to create the database in Supabase, deploy the backend on Railway and the frontend on Vercel are in [DEPLOY.md](DEPLOY.md) (in Spanish).
