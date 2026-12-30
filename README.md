# DialectBridge

DialectBridge is a language learning web app that helps young Sabahans reconnect with their ancestral dialects. It starts with **Kadazan-Dusun** and teaches everyday phrases through short lessons, quizzes and a searchable dictionary, with meanings in both Bahasa Melayu and English.

**Live app:** https://curious-churros-28ea0a.netlify.app

## Features

* **Lessons** in seven themes: Greetings, Family, Colors, Numbers, Food, Nature and Celebrations
* **Quiz mode** at the end of each lesson, with the best score saved for every lesson
* **Dictionary** with search, pronunciation guide and meanings in Bahasa Melayu and English
* **Phrase of the day** on the home page
* **Favorites** to save phrases for later revision
* **Progress tracking** with XP, streaks, badges, mastered phrases and a lessons progress chart
* **Community page** where users share phrases from their own dialect and upvote others' contributions
* **Accounts** with Supabase sign up and sign in. Without Supabase the app runs in a local demo mode that keeps progress in the browser.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS, Motion, Recharts, Supabase (authentication and database), hosted on Netlify.

## Run it on your computer

Requirements: Node.js 18 or later.

```bash
git clone https://github.com/shurayani/DialectBridge.git
cd DialectBridge
npm install
npm run dev
```

The app opens at http://localhost:3000.

### Connect Supabase (optional)

1. Create a project at [supabase.com](https://supabase.com).
2. Create the `profiles` and `community_posts` tables and turn on **Row Level Security** for both.
3. Copy `.env.example` to `.env` and fill in:

| Variable | Where to find it |
|---|---|
| `VITE_SUPABASE_URL` | Supabase → Project Settings → API → Project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase → Project Settings → API → anon public key |

Never commit your `.env` file. It is already listed in `.gitignore`.

Without these values the app runs in **local demo mode**. Accounts and progress are then stored only in the browser, without encryption, so local demo mode is meant for trying the app and not for real accounts.

## Deploy on Netlify

The repository includes `netlify.toml`. On Netlify, choose **Add new site → Import an existing project**, select this repository and add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under **Environment variables**. Every push to `main` redeploys the site.

## Project structure

```
src/App.tsx            all screens: sign in, home, lessons and quiz, dictionary,
                       community, profile
src/constants.ts       Kadazan-Dusun phrases, lessons and categories
src/lib/supabase.ts    Supabase client
server.ts              local development server
netlify.toml           Netlify build settings
```

## About the vocabulary

The phrases and their pronunciations are a learning aid. Kadazan-Dusun has several regional variations, so a word may differ from one district to another. Corrections from native speakers are welcome through the Community page or a GitHub issue.

## Author

Nurshurayani binti Samsudin, Universiti Malaysia Sabah.

The first version of this app was prototyped with Google AI Studio.
