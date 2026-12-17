# Real House Project

This project includes the Real House property website frontend, a production-ready frontend build for Hostinger, and the backend API for property management, authentication and contact handling.

## Tech Stack
- React + Vite
- Node.js + Express
- Supabase
- SMTP email support for enquiries

## Frontend
The frontend is a Vite React app for browsing real estate listings, property uploads, contact forms, and the AI design generator.

### Frontend setup
1. Open a terminal in the `frontend` folder.
2. Run `npm install`.
3. If needed, copy `.env.example` to `.env` and add your environment values.
4. Run `npm run dev` to start the development server.
5. Run `npm run build` to create a production bundle.

## Backend
The backend exposes the API used by the frontend and connects to Supabase for authentication and database access.

### Backend setup
1. Open a terminal in the `backend` folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and fill in the required values.
4. Start the app with `npm run dev` for development or `npm start` for production.

### Deploy on Vercel
1. Push the `backend` folder to a GitHub repository.
2. Import it into Vercel as a Node.js project.
3. Set the environment variables from `.env.example` in the Vercel dashboard.
4. Set the build/start command to the Node server entry point as needed.

### Deploy on Node hosting
1. Upload the backend folder to your hosting provider.
2. Install dependencies with `npm install`.
3. Configure environment variables from `.env.example`.
4. Start the app with `npm start` or configure a process manager such as PM2.

## Hostinger frontend deployment
1. Upload every file from the `frontend-dist` folder to your Hostinger `public_html` directory.
2. Keep the `.htaccess` file in the same folder as `index.html`.
3. If your site is running from a subdirectory, update the Vite `base` path before build.
4. The SPA routing rules in `.htaccess` will redirect unknown paths back to `index.html`.

## Notes
- This package intentionally excludes the separate WhatsApp bot and Twilio integration.
- Do not commit real secrets to source control. Use `.env` locally and in your hosting provider.
