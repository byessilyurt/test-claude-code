# Notes App - Full Stack Note Taking Application

A simple, elegant, and fully functional note-taking application built with modern web technologies. Create, edit, and delete notes with a beautiful, responsive UI.

![Notes App](https://img.shields.io/badge/Next.js-15+-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4+-38B2AC?style=flat-square&logo=tailwind-css)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase)

## Features

- **Create Notes**: Quick and easy note creation with title and content
- **Edit Notes**: Update existing notes seamlessly
- **Delete Notes**: Remove notes you no longer need
- **Real-time Updates**: Changes are instantly reflected in the UI
- **Persistent Storage**: All notes are stored in PostgreSQL database
- **Responsive Design**: Works beautifully on desktop, tablet, and mobile
- **Dark Mode Support**: Automatic dark mode based on system preferences
- **Modern UI**: Clean, intuitive interface built with Tailwind CSS

## Tech Stack

### Frontend
- **Next.js 15+** - React framework with App Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS 4** - Utility-first CSS framework
- **React 19** - UI library

### Backend
- **Next.js API Routes** - Serverless API endpoints
- **Supabase** - PostgreSQL database with real-time capabilities
- **Supabase JS Client** - Database client library

### Deployment
- **Vercel** - Frontend and API hosting (free tier)
- **Supabase** - Database hosting (free tier)

## Prerequisites

- Node.js 18 or higher
- npm or yarn package manager
- Supabase account (free)
- Vercel account (optional, for deployment)

## Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd test-claude-code
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Supabase

1. Create a project at [supabase.com](https://supabase.com)
2. Go to SQL Editor in your Supabase dashboard
3. Run the SQL from `supabase-schema.sql`
4. Get your API credentials from Settings → API

### 4. Configure Environment Variables

```bash
cp .env.local.example .env.local
```

Edit `.env.local` and add your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Project Structure

```
test-claude-code/
├── app/
│   ├── api/
│   │   └── notes/
│   │       ├── route.ts          # GET all, POST new note
│   │       └── [id]/
│   │           └── route.ts      # GET, PUT, DELETE by ID
│   ├── globals.css               # Global styles with Tailwind
│   ├── layout.tsx                # Root layout component
│   └── page.tsx                  # Main notes page (client component)
├── lib/
│   └── supabase.ts               # Supabase client configuration
├── .env.local.example            # Environment variables template
├── .gitignore                    # Git ignore rules
├── DEPLOYMENT.md                 # Deployment instructions
├── next.config.js                # Next.js configuration
├── package.json                  # Dependencies and scripts
├── postcss.config.js             # PostCSS configuration
├── README.md                     # This file
├── supabase-schema.sql           # Database schema
├── tailwind.config.ts            # Tailwind CSS configuration
└── tsconfig.json                 # TypeScript configuration
```

## API Endpoints

### Notes

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/notes` | Get all notes (sorted by creation date) |
| POST | `/api/notes` | Create a new note |
| GET | `/api/notes/[id]` | Get a specific note by ID |
| PUT | `/api/notes/[id]` | Update a specific note |
| DELETE | `/api/notes/[id]` | Delete a specific note |

### Request/Response Examples

**Create Note (POST /api/notes)**
```json
Request:
{
  "title": "My First Note",
  "content": "This is the content of my note"
}

Response:
{
  "id": "uuid",
  "title": "My First Note",
  "content": "This is the content of my note",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z"
}
```

## Database Schema

```sql
CREATE TABLE notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

## Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

### Quick Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Click the button above
2. Connect your GitHub repository
3. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Deploy!

## Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

ISC

## Support

For issues and questions:
- Open an issue on GitHub
- Check [DEPLOYMENT.md](./DEPLOYMENT.md) for troubleshooting

## Future Enhancements

- [ ] User authentication (Supabase Auth)
- [ ] Rich text editor
- [ ] Note categories/tags
- [ ] Search functionality
- [ ] Export notes (PDF, Markdown)
- [ ] Note sharing
- [ ] Collaborative editing
- [ ] Mobile app (React Native)

---

Built with Next.js, TypeScript, Tailwind CSS, and Supabase.
