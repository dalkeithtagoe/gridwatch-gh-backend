# gridwatch-gh-backend
# GridWatch GH — Backend

## What This Project Does
This is the behind-the-scenes server for GridWatch GH. It receives requests from the website, checks user logins, saves accounts and power reports in a PostgreSQL database, counts confirmations, stores bookmarked tips, and restricts admin actions like verifying reports or posting warnings.

## Live Links & Repositories
- **API Server (Render):** `https://<your-render-service>.onrender.com/api`
- **Server Health Check:** `https://<your-render-service>.onrender.com/api/health`
- **Website (GitHub Pages):** `https://<your-username>.github.io/<frontend-repo-name>/`
- **Backend Code (GitHub):** `https://github.com/<your-username>/<backend-repo-name>`
- **Frontend Code (GitHub):** `https://github.com/<your-username>/<frontend-repo-name>`

## Test Login Details
- **Admin Login:** Username: `admin@gridwatch.gh` | Password: `admin123`
- **Regular User Login:** Register through the API/website (or use `testuser@example.com` | `password123` if already in the database).

## Feature Checklist
- ✅ Account sign-up, login, password reset, profile updates, and password changes
- ✅ Scrambled (hashed) passwords so raw passwords are not stored in plain text
- ✅ Saving, searching, sorting, and confirming power outage reports
- ✅ Saving bookmarked tips and listing official warnings
- ✅ Admin-only checks before viewing stats, verifying/deleting reports, or saving warnings
- ✅ Automatic database table setup and health check routes for hosting

## How to Run on Your Computer
1. Open the backend folder and install packages:
   ```bash
   npm install
   ```
2. Paste your PostgreSQL `DATABASE_URL` (plus `PORT=3000` if local) into your .env file.
3. Start the server:
   ```bash
   npm start
   ```

## AI Accountability & Attribution Log
| AI Tool | What It Helped With | What I Checked or Changed |
| :--- | :--- | :--- |
| Chat / Code Assistant | Password hashing (`scrypt`) and keeping new sign-ups as regular users | Tested login, sign-up, and password reset against the database |
| Chat / Code Assistant | Database table setup, safe SQL queries, and error handling | Verified the Render database connection, health check, and report/bookmark routes |
| Chat / Code Assistant | Admin permission checks and README formatting | Tested that non-admin requests are blocked and replaced all placeholder links |

**Personal Reflection:** Scrambling passwords with `scrypt` and defaulting new accounts to regular users kept the server simple while preventing accidental admin access. I also verified the database connection and automatic table setup so the app starts cleanly on Render.
