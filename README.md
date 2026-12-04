# Collabricate

A simple video review and approval tool for freelance video editors.

Live at [collabricate.com](https://collabricate.com).

My code is private, so this repo has no code. It has the story: why I built it, how it works, what broke, and what I learned.

## Why I made it

Freelance editors send a video to a client, then get feedback in emails, WhatsApp messages and voice notes. "Change the thing at around one minute" is not feedback an editor can use.

Tools like Frame.io fix this, but they are built for big teams, and a lot of reviews I read were unhappy ones. A solo editor doesn't need team features or enterprise settings. They need one loop that works:

**upload, timestamped comments, client approval, delivery.**

I don't pitch Collabricate as a "Frame.io alternative". It's a small tool that does one thing well for people who don't need the rest.

## What it does

- Upload a video and get a review link to send to a client. No account needed for the client.
- Clients leave comments pinned to an exact moment in the video.
- Editors resolve comments, upload new versions and track what's approved.
- When everything is approved, send a delivery link with the final file.
- Billing is handled by Stripe, with one plan called Pro.

## Architecture

```mermaid
flowchart LR
    Browser["Browser (React / Next.js)"] -->|REST| API["Laravel API"]
    Browser -->|"multipart upload (direct)"| S3[("AWS S3")]
    API --> DB[("MySQL")]
    API --> Redis["Redis (cache and queues)"]
    S3 --> ECS["ECS task (FFmpeg)"]
    ECS -->|"proxy and thumbnail"| S3
    ECS -->|"callback"| API
    API --> Stripe["Stripe"]
```

- **Frontend:** React, Next.js and TypeScript, styled with Tailwind v4.
- **Backend:** Laravel with MySQL and Redis. Login is Google sign-in or an emailed code, no passwords.
- **Uploads:** the browser sends files straight to S3 in parts, so big files never go through my server. Editors upload files of several GB, and a 16 MB part size with a few parts in parallel keeps it fast and lets it recover from a failed part.
- **Video processing:** a task on ECS runs FFmpeg to make a small proxy video for reviewing, plus thumbnails. As an example, a 132 MB test video became a 2.9 MB proxy. When it's done, it tells Laravel, which finishes the records.

## Decisions and why

**Review links and delivery links are different things.** A review link shows the proxy quality, is for feedback and expires. A delivery link gives the final file, tracks downloads and stays alive. Mixing them would have made both worse, so they are separate in the database.

**Status is derived, not stored.** An asset or project status comes from what's inside it (versions, comments, approvals). One less thing to get out of sync.

**Comment resolution is tracked.** Editors need to see which notes are still open, because that is what "done" means to them.

**One global upload drawer.** Uploads keep running while you move around the app, using React context.

**UUIDs and counters.** UUID primary keys everywhere, and denormalized counters like storage used per user, so the app doesn't run heavy aggregation queries.

**Some rules live in the app, not in the database.** When a constraint can't be expressed cleanly in SQL, I enforce it in Laravel and test it.

**No team features, on purpose.** Every feature I didn't build is one a solo editor doesn't have to learn.

## Hard problems I solved

**Pagination bugs.** My infinite scroll uses cursor-based pagination. It had two bugs: an ambiguous column name in joins, and duplicate items at page boundaries. The fix was making the cursor unique and explicit.

**A `firstOrCreate` that created duplicates.** I had put a random token in the search criteria, so it never matched and always created a new row. Values that only belong in creation go in the second argument.

**Polymorphic review links.** Review links can point to different kinds of things, and loading them with nested relations was slow and messy. `morphWith` made nested eager loading work.

**The circular foreign key.** Assets point to their current version, and versions point to their asset. I create `assets` first without the pointer, then add it in a second migration after `versions` exists.

**FFmpeg in the cloud (first version).** My first version ran on Google Cloud, and FFmpeg was full of surprises there:
- Pass FFmpeg a local file, not a signed URL or a pipe. Pipes caused seek failures, and HTTPS inside containers caused crashes.
- Set the thread count yourself. The container couldn't tell me how many CPUs I really had, so FFmpeg started too many threads.
- CPU was throttled between requests, which made transcoding crawl until I changed the billing mode.
- Always drain FFmpeg's progress output, or its buffer fills and it freezes.
- Python needed unbuffered logging, otherwise logs disappeared when the process ended.

I later moved everything to AWS (S3 for storage, ECS for processing), and the move is complete.

**Reusable data hooks.** I wrote React Query hooks for infinite and finite lists, with helpers to add or update items in the cache without refetching. Every list in the app uses them.

## Testing and shipping

- 120 backend tests, 57 frontend tests and Playwright end-to-end tests.
- GitHub Actions on every push to main:
  1. Detect which side changed, backend, frontend or both.
  2. Run tests for each changed side.
  3. Run the end-to-end tests.
  4. Deploy the backend if it changed.
  5. Deploy the frontend.

## What I learned

- **Pick the boring path for uploads.** Direct-to-storage uploads with multipart parts beat anything clever I tried.
- **Test video processing with real, ugly files.** Vertical videos, huge files and odd formats broke things that worked on my test clip.
- **I trusted the idea without validating it first.** I looked at the negative reviews of bigger tools and decided there was a gap. It's the part I would approach differently next time. The product is built, and now the real work is getting people to find it: SEO pages, a blog for editors, and a demo people can try without signing up.
- **Doing less is a feature.** The product is easier to explain because it's small.

## Stack

Laravel, MySQL, Redis, React, Next.js, TypeScript, Tailwind v4, AWS S3, AWS ECS, FFmpeg, Stripe, Playwright, GitHub Actions.
