# Resource Planning App

This is a Next.js application for booking company resources (parking places, office desks, etc.) with Supabase authentication and Netlify deployment.

## Setup
1. Copy `.env.local.example` to `.env.local` and fill in your Supabase and Netlify credentials.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Deploy to Netlify:
   ```bash
   netlify deploy --prod
   ```

## Features
- Supabase Auth for user authentication
- Resource booking and admin management
- Responsive UI (mobile/desktop)
- Ready for Netlify deployment

## Environment Variables
See `.env.local.example` for required variables.
