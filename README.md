# Hi, I'm Matt Abraham

**Management Information Systems @ Iowa State University**  
**Minors in Applied Artificial Intelligence & Data Science**

I build technology, analytics, and AI solutions that help organizations operate more efficiently and make better decisions.

My projects start with practical problems: disconnected spreadsheets, repetitive reporting, or useful information that is difficult to act on. I enjoy understanding the workflow, defining requirements, and turning an idea into something people can use.

I use AI-assisted development alongside analytics and business technology tools. My focus is on connecting the problem, the product, and the people using it.

---

## Featured Projects

### ATO Executive System - Operations Management Platform

**A deployed platform supporting a 160+ member organization**

As Vice President of my fraternity, I encountered scattered attendance records, fragmented recruitment information, inconsistent reporting, and officer transitions that depended on institutional memory.

I developed ATO Executive System to bring those workflows into one role-based platform. It is actively used as the organization’s system of record.

#### Impact

- Consolidated eight disconnected operational workflows into a platform used by 160+ members
- Eliminated roughly six hours per month of manual reconciliation
- Reduced weekly reporting preparation from about two hours to under ten minutes
- Translated requirements from 10+ officer roles into permissions and workflows
- Centralized operational information and officer transition documentation

#### Key Features

- 27 modules covering attendance, finance, recruitment, academics, judicial cases, and other chapter operations
- Attendance tracking connected to accountability and finance workflows
- Recruitment CRM with pipeline tracking and bid scoring
- Financial management for dues, fines, payment plans, expenses, and budgets
- Executive dashboards and a weighted Chapter Health Score
- Firebase authentication, real-time data synchronization, and access controls
- Public demo with fictional data and an interactive role switcher

**Built With:** JavaScript · HTML/CSS · Firebase Authentication · Cloud Firestore · Vercel · Git/GitHub

**[Explore the Repository](https://github.com/mattabe212400/ATO-Executive-System-Demo)** · **[Try the Demo](https://demo.atoexec.com)**

---

### Bearlytics - Chicago Bears Business Intelligence Platform

**Ten NFL seasons transformed into executive-level reporting**

Bearlytics applies business intelligence principles to Chicago Bears performance and roster investment across the 2016–2025 seasons.

I developed the project to practice the complete analytics workflow: collect data, validate it, model it in SQL, define business metrics, and communicate findings through interactive dashboards.

#### Key Features

- Python ETL pipeline collecting and transforming nflverse data across ten seasons
- Automated validation covering 1,846 records with zero final data-quality errors
- Nine-table SQLite star schema designed for analytical reporting
- 15 business-focused SQL queries and seven reusable reporting views
- Power BI semantic model with 30+ DAX measures
- Five dashboards covering franchise performance, player production, roster investment, and league benchmarking

**Built With:** Python · pandas · requests · SQLite · SQL · Power BI · DAX · nflverse

**[Explore the Repository](https://github.com/mattabe212400/Bearlytics)** · **[View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZDhjMzEwMTYtZjFmMC00NTE0LWIxNDgtZjdiNmUxMDU0YzMwIiwidCI6IjAzNDdkODlhLTAxNzQtNGRkMy1hZGViLTMzMzljODljMzVmNSIsImMiOjN9)**

---

### IT Ticket Assistant - AI-Assisted Support Routing

**AI 2010 individual project · A support-routing prototype evaluated against keyword rules**

I built an n8n and Gemini workflow that reads public Microsoft Q&A support questions, recommends an IT support team, and flags unclear requests for human review. I collected and labeled 60 questions, used 40 for development, and reserved 20 for a final comparison with a keyword-based workflow.

#### Results

- Correctly categorized 16 of 20 held-out questions (80%), compared with 12 of 20 (60%) for keyword rules
- Sent 2 of 16 clear questions to unnecessary human review, compared with 6 of 16 for keyword rules
- Flagged 2 of 4 questions expected to need human review, highlighting the need for staff oversight

**Built With:** n8n · Gemini · Google Sheets · Python · Google Colab

**[Explore the Repository](https://github.com/mattabe212400/IT-Ticket-Assistant)** · **[View the Poster](https://github.com/mattabe212400/IT-Ticket-Assistant/blob/main/docs/project_poster.pdf)**

---

### Predict the Play - NFL Run vs. Pass Prediction

**DS 2010 team project with Keenan Schroeder · Predicting plays from pre-snap information**

Using nflverse play-by-play data, we explored historical passing trends and compared five classification approaches. We kept plays from the same game together during training and testing, then evaluated whether our finished 2024 model held up on the 2025 season.

#### Results

- Tuned Random Forest reached 69.60% accuracy on 6,703 plays from 55 held-out 2024 games, versus a 55.33% always-pass baseline
- Reached 69.21% accuracy on 32,813 plays from 2025 without retraining
- Found that yards to go, time remaining, down, and score were among the most useful predictors

**Built With:** Python · pandas · scikit-learn · nflverse · Matplotlib · Seaborn

**[Explore the Repository](https://github.com/mattabe212400/Predict-the-Play)** · **[View the Notebook](https://github.com/mattabe212400/Predict-the-Play/blob/main/notebooks/predict_the_play.ipynb)**

---

### TapTrack - Sports Bar Sales Database

**MIS 3200 group project · A MySQL database linking sales, events, and promotions**

We designed a database for Stan Tap, a sports bar in Ames, Iowa, so a manager could see what sells, which customers come back, and what was sold during each event. As project lead, I oversaw the project, assigned roles, came up with the business questions behind the SQL, and did the writing. All of the data is made up for the class, and the bar does not use the database.

#### Key Features

- Seven linked tables covering customers, orders, menu items, events, and promotions
- 10 SQL queries, each answering a question a manager could ask
- Built-in rules that reject bad data, such as negative prices or a discount with no promotion
- Sample data that tests real situations, including walk-in customers and cancelled orders

**Built With:** MySQL · SQL · Data modeling

**[Explore the Repository](https://github.com/mattabe212400/TapTrack)** · **[View the Poster](https://github.com/mattabe212400/TapTrack/blob/main/docs/project_poster.pdf)**

---

## Leadership & Organizational Experience

I served as **Vice President and Head of the Judicial Board** for a 160+ member organization.

My responsibilities included internal operations, executive coordination, accountability processes, and reporting. Working with officers, committees, and members shaped how I approach technology: understand the process, gather requirements, and build a system that makes the work easier to manage.

### Leadership Highlights

- Oversaw internal operations across five committees
- Led a nine-member Judicial Board
- Coordinated officer deliverables and follow-up using KPI dashboards
- Led the development and rollout of a chapter-wide operations platform
- Standardized judicial documentation and case tracking
- Coordinated a 110-page chapter report that helped secure the ATO True Merit Award

This experience let me apply requirements gathering, stakeholder management, process improvement, and project implementation outside the classroom.

---

## Technologies & Skills

The project sections describe the technologies used in each application. The skills below reflect the areas I emphasize in my coursework, resume, and professional development.

| Area | Technologies & Practices |
| --- | --- |
| **Data & Analytics** | Power BI, DAX, SQL, MySQL, Python (pandas), ETL, dimensional modeling, Excel, scikit-learn |
| **Development** | JavaScript, HTML/CSS, Python, Firebase / Firestore, Vercel, Git/GitHub, role-based access control |
| **AI & Automation** | Gemini, n8n, AI-assisted development, Microsoft Copilot, Azure AI, workflow automation |
| **Business Technology** | Systems analysis & design, requirements gathering, process improvement, stakeholder management |

---

## Connect

I’m interested in connecting with people working in business technology, analytics, applied AI, product development, and operational improvement.

**[LinkedIn](https://www.linkedin.com/in/mabe2124/)** · **[GitHub](https://github.com/mattabe212400)**
