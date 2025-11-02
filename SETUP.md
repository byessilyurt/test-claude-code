# Quick Setup Guide

Follow these steps to get your Notes App running!

## Step 1: Set Up Supabase (5 minutes)

### Create Your Supabase Project

1. Go to **[https://supabase.com](https://supabase.com)**
2. Click **"Start your project"** → Sign in with GitHub
3. Click **"New Project"**
4. Fill in the form:
   - **Name**: `notes-app` (or whatever you prefer)
   - **Database Password**: Create a strong password and **SAVE IT**
   - **Region**: Choose the closest region to you
   - **Plan**: Free
5. Click **"Create new project"**
6. ⏰ Wait 2-3 minutes for setup to complete

### Set Up the Database

1. In your Supabase dashboard, click **"SQL Editor"** (left sidebar)
2. Click **"New query"**
3. Open the file `supabase-schema.sql` in this project
4. Copy ALL the SQL code from that file
5. Paste it into the Supabase SQL Editor
6. Click **"Run"** (or press Cmd/Ctrl + Enter)
7. You should see ✅ **"Success. No rows returned"**

### Get Your API Keys

1. Click **"Settings"** (⚙️ gear icon in left sidebar)
2. Click **"API"** under Project Settings
3. Copy these two values (you'll need them in the next step):

   📋 **Copy this:**
   - **Project URL** (looks like `https://xxxxx.supabase.co`)
   - **anon public key** (under "Project API keys")

## Step 2: Configure Environment Variables (1 minute)

1. In your project folder, copy the example file:
   ```bash
   cp .env.local.example .env.local
   ```

2. Open `.env.local` in your editor

3. Replace the placeholder values with your Supabase credentials:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
   ```

4. Save the file

## Step 3: Install & Run (2 minutes)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser to **[http://localhost:3000](http://localhost:3000)**

4. 🎉 **You should see your Notes App!**

## Step 4: Test It Out

1. **Create a note**: Enter a title and content, click "Create Note"
2. **Edit a note**: Click "Edit" on any note, modify it, click "Update Note"
3. **Delete a note**: Click "Delete" on any note
4. **Refresh the page**: Your notes should persist!

If everything works, you're ready to deploy!

## Step 5: Deploy to Vercel (Optional - 5 minutes)

See [DEPLOYMENT.md](./DEPLOYMENT.md) for full deployment instructions.

### Quick Deploy

1. Push your code to GitHub
2. Go to [https://vercel.com](https://vercel.com)
3. Sign in with GitHub
4. Click "Add New..." → "Project"
5. Import your repository
6. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
7. Click "Deploy"
8. Wait 2-3 minutes
9. Get your live URL! 🚀

## Troubleshooting

### "Failed to load notes" error?
- ✅ Check that `.env.local` has the correct values
- ✅ Verify you ran the SQL schema in Supabase
- ✅ Make sure your Supabase project is active (not paused)

### Build errors?
- ✅ Make sure you ran `npm install`
- ✅ Check that Node.js version is 18+: `node --version`
- ✅ Delete `node_modules` and `.next`, then run `npm install` again

### Can't connect to database?
- ✅ Double-check your Supabase URL and anon key
- ✅ Make sure there are no extra spaces in `.env.local`
- ✅ Restart the dev server: Stop it (Ctrl+C) and run `npm run dev` again

## Need Help?

1. Check [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions
2. Check [README.md](./README.md) for full documentation
3. Open an issue on GitHub

---

**What you'll need from Supabase:**
- ✅ Project URL
- ✅ Anon/Public API Key

**What you'll need for deployment:**
- ✅ GitHub account
- ✅ Vercel account (free)

That's it! 🎉
