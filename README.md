# TubeShelf

> Your personal, annotated library for YouTube videos.

TubeShelf is a bookmark manager designed for learners and researchers. It allows you to curate a personal library of YouTube videos, organize them with tags, and keep persistent notes for each video—solving the problem of the clutter and lack of context in standard "Watch Later" lists.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Database:** PostgreSQL with Drizzle ORM
- **Styling:** Tailwind CSS & shadcn/ui
- **Integration:** YouTube Data API
- **Validation:** Zod

## Features

- 📺 **Smart Import:** Paste a YouTube URL to automatically fetch title, thumbnail, and metadata.
- 🏷️ **Tagging System:** Organize your library with custom tags.
- 📝 **Contextual Notes:** Write and save notes directly alongside the video player.
- ✅ **Progress Tracking:** Mark videos as watched or in-progress.
- 🔍 **Search & Filter:** Quickly find content in your library.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd tubeshelf
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env.local` file with the following:
   ```env
   DATABASE_URL="postgresql://..."
   YOUTUBE_API_KEY="your_api_key"
   ```

4. **Run Database Migrations**
   ```bash
   npm run db:push
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

## Documentation

- [Task List](./TASKLIST.md) - Track project progress
- [Learnings](./LEARNINGS.md) - Dev log and architectural decisions
- [Rules](./.dev0/RULES.md) - Project coding standards