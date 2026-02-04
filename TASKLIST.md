# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Configuration & Environment Setup**
  Initialize the project environment. Create an `env.ts` file using `zod` or `t3-env` to validate environment variables (DATABASE_URL, YOUTUBE_API_KEY). Configure the Drizzle ORM client connection in `lib/db.ts`. Ensure the project builds with these basic configurations.

- [ ] ⏳ **Database Schema Definition**
  Define the Drizzle schema in `db/schema.ts`. We need tables for: `videos` (id, youtubeId, title, description, thumbnailUrl, duration, isWatched, createdAt), `tags` (id, name, slug), `video_tags` (many-to-many relation), and `notes` (id, videoId, content). Run the migration generation command to create the initial SQL migration file.

- [ ] ⏳ **YouTube Metadata Utility**
  Create a server-side utility `lib/youtube.ts`. This should export a function `getVideoDetails(url: string)` that extracts the YouTube ID from a standard URL, calls the YouTube Data API (or oEmbed), and returns a normalized object containing the title, description, thumbnail URL, and duration. Handle invalid URLs gracefully.

## Phase 2

- [ ] ⏳ **Add Video Feature (Server Action & UI)**
  Implement the 'Add Video' flow. Create a Server Action `addVideo` that accepts a URL, uses the utility from Task 3 to fetch metadata, and inserts the record into the `videos` table using Drizzle. Create a simple UI component (Dialog or Form) to input the URL and trigger this action.

- [ ] ⏳ **Video Library Grid Display**
  Create the main dashboard page. Fetch all videos from the database using Drizzle. Display them in a responsive grid using a new `VideoCard` component. The card should show the thumbnail, title, and a 'Watched' badge if applicable.

- [ ] ⏳ **Video Detail Page & Player**
  Create a dynamic route `/video/[id]`. This page should fetch the specific video data. Embed the YouTube video using an iframe or `react-player`. Display the video title and description below the player.

## Phase 3

- [ ] ⏳ **Notes System Implementation**
  Add a textarea/editor to the Video Detail page. Create a Server Action to save/update the `notes` content for that video in the database. Ensure the notes persist and load when the page is refreshed.

- [ ] ⏳ **Tagging System Logic**
  Implement the backend logic and UI for tags. Allow users to create new tags or select existing ones on the Video Detail page. Update the schema relations. Create Server Actions to associate tags with videos.

- [ ] ⏳ **Watch Status Toggle**
  Add a button to the Video Card and Detail page to toggle the `isWatched` boolean. Use a Server Action to update the database and revalidate the path to update the UI immediately.

## Phase 4

- [ ] ⏳ **Search and Filter Implementation**
  Add a search bar and tag filter dropdown to the main dashboard. Update the database query to accept search params (LIKE query for title, exact match for tags) and filter the results displayed in the grid.

- [ ] ⏳ **UI Polish & Empty States**
  Review the app for visual polish. Add empty states (e.g., 'No videos found') for the grid. Add loading skeletons for the video fetch operations. Ensure the layout is fully responsive on mobile.

---

_Last updated by dev0 automation_
