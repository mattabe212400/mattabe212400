# Hi, I'm Matt Abraham

**Management Information Systems @ Iowa State University**  
**Minors in Applied Artificial Intelligence & Data Science**

I build technology, analytics, and AI solutions that help organizations operate more efficiently and make better decisions.

I'm interested in taking practical business problems—from disconnected spreadsheets to underused data—and turning them into tools people can actually use. My projects combine systems analysis, software development, analytics, and AI to improve how organizations manage information and get work done.

---

# What I'm Building

## ATO Executive System — Operations Management Platform

**A deployed operations platform serving a 160+ member organization**

As Vice President of my fraternity, I encountered attendance spreadsheets, scattered recruitment information, inconsistent reporting, and officer transitions that depended on institutional memory.

I built ATO Executive System to bring those workflows into one role-based platform. It is deployed and actively used as the organization's system of record.

### Impact

- Consolidated eight disconnected operational workflows into a platform used by 160+ members
- Eliminated roughly six hours per month of manual reconciliation
- Reduced weekly reporting preparation from about two hours to under ten minutes
- Translated requirements from 10+ officer roles into role-based access and workflows
- Centralized operational information and role-specific transition documentation

### Highlights

- 27 operational modules covering attendance, finance, recruitment, academics, judicial cases, and more
- Attendance tracking connected to accountability and finance workflows
- Recruitment CRM with pipeline tracking and bid scoring
- Financial management for dues, fines, payment plans, expenses, and budgets
- Executive dashboards and a weighted Chapter Health Score
- Officer transition documentation and structured meeting notes
- Firebase Authentication, Firestore synchronization, and security rules
- Public portfolio demo with fictional data and an interactive role switcher

**Tech Stack:** JavaScript · HTML/CSS · Firebase Authentication · Cloud Firestore · Vercel · Git/GitHub

**[Explore the Repository](https://github.com/mattabe212400/OpsCore)** · **[Try the Demo](https://demo.atoexec.com)**

---

## Otis AI — Alumni Networking & Outreach

**A networking application that turns an alumni directory into relevant connections and personalized outreach drafts**

Alumni directories contain useful connections, but students still have to identify relevant people, compare their backgrounds, and decide how to start a conversation.

I built Otis to connect those steps in one workflow: enter career preferences, review ranked alumni, understand the matching evidence, and prepare an editable first email.

The private chapter application combines authenticated directory access with Gemini-assisted drafting. The public portfolio demo uses fictional alumni and browser-based templates so visitors can explore the experience without an account or API keys.

### Highlights

- Weighted matching across company, industry, and city preferences
- Transparent “Why this match?” explanations with exact, related, and possible-match labels
- Company and location normalization to handle inconsistent directory text
- Firebase email/password authentication and password reset
- Server-side session verification and active membership checks through Firebase Admin
- Firestore membership records protected from browser access
- Private CSV processing on the server after authorization
- Google Gemini API integration through `@google/genai` for assisted drafting and industry suggestions
- Limited AI inputs, server-filled directory facts, and template fallback when Gemini is unavailable
- Editable email composer with regeneration confirmation, copy controls, and draft isolation
- Separate static portfolio demo with 36 fictional alumni and no production integrations

**Private Application:** Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Node.js · Firebase Authentication · Cloud Firestore · Firebase Admin SDK · Google Gemini API · `@google/genai`

**Public Demo:** Next.js Static Export · React · TypeScript · Tailwind CSS · Vitest · Browser-Based Matching · Local Email Templates

**[Explore the Public Demo Repository](https://github.com/mattabe212400/OtisAI)**

---

## Bearlytics — Chicago Bears Business Intelligence Platform

**An end-to-end analytics project covering ten NFL seasons, from raw data to executive reporting**

Bearlytics applies business intelligence principles to Chicago Bears performance and roster investment across the 2016–2025 seasons.

I built the project to practice the complete analytics workflow: collect data, validate it, model it in SQL, define business metrics, and communicate findings through interactive dashboards.

### What I Built

- Python ETL pipeline collecting and transforming nflverse data across ten seasons
- Automated validation covering 1,846 records with zero final data-quality errors
- Nine-table SQLite star schema designed for analytical reporting
- 15 business-focused SQL queries and seven reusable reporting views
- Power BI semantic model with 30+ DAX measures
- Five interactive dashboards covering franchise performance, player production, roster investment, and league benchmarking

**Tech Stack:** Python · pandas · requests · SQLite · SQL · Power BI · DAX · nflverse

---

# Leadership & Organizational Experience

I serve as **Vice President and Head of the Judicial Board** for a 160+ member organization.

My responsibilities include internal operations, executive coordination, accountability processes, and reporting. Working with officers, committees, and members has shaped how I approach technology: understand the workflow, gather requirements from the people doing the work, and build something that makes their responsibilities easier to manage.

### Leadership Highlights

- Oversee internal operations across five committees
- Lead a nine-member Judicial Board
- Coordinate officer deliverables and follow-up using KPI dashboards
- Developed and deployed a chapter-wide operations platform
- Standardized judicial documentation and case tracking
- Previously coordinated a 110-page chapter report that helped secure the ATO True Merit Award

These experiences connect my technical projects to requirements gathering, stakeholder management, process improvement, and implementation.

---

# Technologies & Skills

| Area | Technologies & Practices |
|---|---|
| **Analytics & BI** | Power BI, DAX, Excel, SQL, pandas, nflverse |
| **Data Engineering** | Python, requests, ETL, data validation, dimensional modeling |
| **Databases** | SQLite, MySQL, Cloud Firestore |
| **Frontend Development** | JavaScript, TypeScript, React, Next.js, HTML, CSS, Tailwind CSS |
| **Backend & Authentication** | Node.js, Next.js API routes, Firebase Authentication, Firebase Admin SDK, server-side sessions |
| **AI & Automation** | Google Gemini API, `@google/genai`, prompt engineering, AI-assisted development, Microsoft Copilot, Azure AI |
| **Testing & Delivery** | Vitest, Git, GitHub, Vercel, static-site builds |
| **Business Technology** | Systems analysis, requirements gathering, process improvement, stakeholder management, role-based access control |

---

# What's Next

With my Spring 2027 internship secured and a Summer 2027 IT internship at Land O’Lakes ahead, I'm focused on strengthening the skills I'll bring into a professional technology team.

I'm continuing to improve my projects, deepen my knowledge of AI and analytics, and build experience translating business needs into reliable systems.

This GitHub documents what I'm building, what I'm learning, and how I'm applying technology to practical organizational problems.

---

# Connect

I'm interested in conversations about business technology, analytics, applied AI, product development, and operational improvement.

**[LinkedIn](https://www.linkedin.com/in/mabe2124/)** · **[GitHub](https://github.com/mattabe212400)**
