# wisp-keepalive

Pings `https://wisp-36v3.onrender.com/api/health` every 5 minutes via GitHub Actions so the free Render instance does not spin down.

Why: Render free web services sleep after about 15 minutes without traffic. A sleeping WISP opens slowly and its reminder timer does not run.

Notes

- Scheduled workflows run only from the default branch.
- GitHub disables scheduled workflows after 60 days without repository activity. Push any commit (or run the workflow by hand) to re-enable.
- GitHub may delay scheduled runs by a few minutes under load; 5-minute pings still fit the 15-minute sleep window.
