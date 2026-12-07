# StudyFlow — Dual-Mode Student OS

**Live Demo:** https://studyflow-yldi.onrender.com

StudyFlow is a full-stack, dual-mode student productivity SaaS platform that separates an institutional **Academic ERP** (attendance, fees, assignments, placements, and multi-tenant college management) from a gamified **Personal OS** (Pomodoro Focus Arena, XP & streaks, daily quests, Study Guild peer chat, and customizable UI themes).

> **Note:** The full production source code is maintained in a private repository. Use the **Live Demo** link above to explore the deployed application.

---

## Key Features

### Personal Mode (Gamified Student OS)
- **Focus Arena & Pomodoro Timer:** Track focus sessions with live XP rewards, streaks, and 7-day activity analytics.
- **Trophy Room & Achievements:** 112+ unlockable achievements across focus, streaks, quests, and scrolls.
- **Study Guild & Bonds:** Connect with peers, form co-op Study Bonds, and chat in real time.
- **Music & Vibe Sync:** Import and manage up to 5 permanent **Spotify** or **YouTube** playlists/tracks directly inside Personal Mode.
- **Scrolls & Ranks:** Date/year-filtered daily study logs and live XP leaderboard.

### College / Academic ERP Mode
- **Role-Based Access Control (RBAC):** Granular permissions for Students, Teachers, HODs, and Super Admins, including branch-scoped HOD consoles and drag-and-drop role hierarchy.
- **Multi-Tenant College Management:** Isolate institutions, enforce domain seat limits, suspend/activate tenants, and bulk-import members via CSV.
- **Academic Operations:** Attendance tracking, batch/year-back promotion controls, assignments, fees, and placement updates.
- **Announcements & Blasts:** Send targeted email and in-app notifications to students and faculty.

---

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Node.js, Express.js, JWT Authentication
- **Database:** MongoDB Atlas
- **Deployment:** Render
