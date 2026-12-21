# GridWatch GH — Backend

## Project Overview
This is the behind-the-scenes server for GridWatch GH. It receives requests from the website, checks user logins, saves, edits and removes advisories, saves accounts and power reports in a PostgreSQL database, counts confirmations, stores bookmarked tips, and restricts admin actions like verifying reports or posting warnings.

## Live Links & Repositories
- **API Server (Render):** `https://gridwatch-gh-backend-fyly.onrender.com/api`
- **Server Health Check:** `https://gridwatch-gh-backend-fyly.onrender.com/api/health`
- **Backend Code (GitHub):** `https://github.com/dalkeithtagoe/gridwatch-gh-backend.git`

## Test Login Details
- **Admin Login:** Username: `admin@gridwatch.gh` | Password: `admin123`
- **Test User Login:** Username: `testuser@example.com` | Password: `password123` 
- **Regular User Login:** Sign up on the website account page with your email and password. Use the same credentials to log in.

## Feature Checklist
- ✅ Account sign-up, login, logout, password reset, profile updates, and password changes.
- ✅ Scrambled (hashed) passwords so raw passwords are not stored in plain text.
- ✅ Saving, searching, sorting, and confirming power outage reports.
- ✅ Saving, searching, sorting, and confirming power advisory tips.
- ✅ Saving bookmarked tips and listing official warnings.
- ✅ Admin-only checks before viewing stats, verifying/deleting reports, or publishing, editing or deleting advisories.
- ✅ Automatic database table setup and health check routes for hosting.

## How to Run on Your Computer
1. Open the backend folder and install packages:
   ```bash
   npm install
   ```
2. Paste your PostgreSQL
   ```bash
   DATABASE_URL=postgresql://YOUR_USERNAME:YOUR_PASSWORD@YOUR_HOST/YOUR_DATABASE_NAME (plus `PORT=3000` if local) into your .env file.
   ```
4. Start the server:
   ```bash
   node server.js or npm start
   ```

## AI Accountability & Attribution Log
| AI Tool | What It Helped With | What I Checked or Changed |
| :--- | :--- | :--- |
| Claude / Gemini| Password hashing (`scrypt`) and keeping new sign-ups as regular users | Tested login, sign-up, and password reset against the database |
| Claude / Gemini| Database table setup, safe SQL queries, and error handling | Verified the Render database connection, health check, and report/bookmark routes |
| Claude / Gemini | Admin permission checks and README formatting | Tested that non-admin requests are blocked and customizing README template |

**Personal Reflection:** Scrambling passwords with `scrypt` and defaulting new accounts to regular users kept the server simple while preventing accidental admin access. I also verified the database connection and automatic table setup so the app starts cleanly on Render. I also tested the connection between my website and database by ensuring that user records that were posted or entered on the website were successfully stored in the database through the use of select querries such as (SELECT * FROM REPORTS).
