# Deployment Guide

This guide will walk you through deploying your Notes App to production.

## Prerequisites

- Node.js 18+ installed locally
- Git installed
- GitHub account
- Supabase account (free)
- Vercel account (free)

## Step 1: Set Up Supabase Database

1. **Create a Supabase Project**
   - Go to [https://supabase.com](https://supabase.com)
   - Click "Start your project"
   - Sign in with GitHub (recommended)
   - Click "New Project"
   - Fill in:
     - Project name: `notes-app` (or your preferred name)
     - Database password: Create a strong password (save it securely)
     - Region: Choose closest to your users
     - Pricing plan: Free tier is sufficient
   - Click "Create new project"
   - Wait 2-3 minutes for the project to be set up

2. **Run the Database Schema**
   - In your Supabase project dashboard, click on "SQL Editor" in the left sidebar
   - Click "New query"
   - Copy the contents of `supabase-schema.sql` from this repository
   - Paste it into the SQL editor
   - Click "Run" to create the `notes` table and set up triggers
   - You should see "Success. No rows returned"

3. **Get Your API Credentials**
   - Click on "Settings" (gear icon) in the left sidebar
   - Click on "API" under Project Settings
   - You'll need two values:
     - **Project URL**: Copy the URL under "Project URL" (starts with `https://`)
     - **Anon/Public Key**: Copy the key under "Project API keys" → "anon public"
   - Save these values - you'll need them in the next step

## Step 2: Configure Environment Variables

### For Local Development

1. Copy the example environment file:
   ```bash
   cp .env.local.example .env.local
   ```

2. Edit `.env.local` and add your Supabase credentials:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
   ```

3. Save the file

### For Vercel Deployment

You'll add these in the Vercel dashboard (explained in Step 4)

## Step 3: Test Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

4. Test the app:
   - Create a new note
   - Edit a note
   - Delete a note
   - Refresh the page to verify data persists

If everything works, you're ready to deploy!

## Step 4: Deploy to Vercel

### Option A: Deploy via Vercel Dashboard (Easiest)

1. **Push to GitHub**
   - If you haven't already, push your code to GitHub:
     ```bash
     git add .
     git commit -m "Initial commit: Notes app"
     git push -u origin claude/fullstack-note-app-011CUidUjE4EWugRY1NwHaRL
     ```

2. **Connect to Vercel**
   - Go to [https://vercel.com](https://vercel.com)
   - Click "Sign Up" and sign in with GitHub
   - Click "Add New..." → "Project"
   - Import your GitHub repository
   - Click "Import" next to your repository

3. **Configure Project**
   - Framework Preset: Next.js (should auto-detect)
   - Root Directory: `./` (default)
   - Build Command: `npm run build` (default)
   - Output Directory: `.next` (default)

4. **Add Environment Variables**
   - Click on "Environment Variables"
   - Add the following variables:
     - Key: `NEXT_PUBLIC_SUPABASE_URL`
       Value: Your Supabase URL from Step 1
     - Key: `NEXT_PUBLIC_SUPABASE_ANON_KEY`
       Value: Your Supabase anon key from Step 1
   - Make sure both are added for Production, Preview, and Development

5. **Deploy**
   - Click "Deploy"
   - Wait 2-3 minutes for the build to complete
   - Once done, you'll get a URL like `https://your-app.vercel.app`
   - Click "Visit" to see your live app!

### Option B: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel
   ```

4. **Add Environment Variables**
   ```bash
   vercel env add NEXT_PUBLIC_SUPABASE_URL
   vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY
   ```
   Follow the prompts to add the values for each environment

5. **Deploy to Production**
   ```bash
   vercel --prod
   ```

## Step 5: Verify Deployment

1. Visit your Vercel URL
2. Create a test note
3. Refresh the page to verify it persists
4. Check the Supabase dashboard → Table Editor → notes to see your data

## Automatic Deployments

Once connected to Vercel:
- Every push to your main branch triggers a production deployment
- Pull requests get preview deployments automatically
- You can view deployment logs in the Vercel dashboard

## Troubleshooting

### "Failed to load notes" Error
- Check that environment variables are set correctly in Vercel
- Verify your Supabase project is running (not paused due to inactivity)
- Check Supabase logs in the dashboard

### Build Errors
- Make sure all dependencies are in `package.json`
- Check build logs in Vercel dashboard
- Try building locally: `npm run build`

### Database Connection Issues
- Verify your Supabase project URL and API key
- Check that Row Level Security policies are set correctly
- Try the SQL query again in Supabase SQL Editor

## Custom Domain (Optional)

1. In Vercel dashboard, go to your project
2. Click "Settings" → "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions
5. Wait for DNS propagation (can take up to 48 hours)

## Security Notes

- The current setup uses public RLS policies (anyone can read/write)
- For production, consider adding authentication (Supabase Auth)
- Never commit `.env.local` to git (already in `.gitignore`)
- Rotate API keys if accidentally exposed

## Monitoring

- View deployment logs: Vercel Dashboard → Your Project → Deployments
- View database activity: Supabase Dashboard → Database → Logs
- Set up alerts in both platforms for errors

## Scaling

The free tiers include:
- **Vercel**: 100GB bandwidth, unlimited deployments
- **Supabase**: 500MB database, 2GB bandwidth, 50,000 monthly active users

Both platforms offer paid tiers if you need more resources.

## Next Steps

- Add user authentication with Supabase Auth
- Implement rich text editor for notes
- Add note categories/tags
- Enable search functionality
- Add dark mode toggle
- Set up analytics with Vercel Analytics

## Support

- Vercel Docs: https://vercel.com/docs
- Supabase Docs: https://supabase.com/docs
- Next.js Docs: https://nextjs.org/docs
