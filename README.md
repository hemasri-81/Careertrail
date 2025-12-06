# 🎓 CareerTrail – AI-Powered College Placement Portal

Empowering campuses with intelligent career management, one click at a time!

***

## 🚀 Overview

**CareerTrail** is an **AI-integrated college placement management portal** built using the **MEAN Stack (MongoDB, Express, Angular, Node.js)** and **AIML** components for automated analysis and intelligent predictions.  
The platform streamlines the interaction between **students, recruiters, and administrators** by offering tools for **resume tracking, ATS scoring, job recommendations, and LinkedIn optimization** — all in one place.

***

## 💡 Key Features

### 🎯 Student Panel
- 🌐 Create & manage professional **student profiles**.
- 📄 Upload resumes and get **ATS compliance analysis** with detailed improvement feedback.
- 🤖 Receive **AI-based career and LinkedIn suggestions**.
- 🧾 Track job/internship applications and statuses in real time.
- 💻 Connect and track all your **coding platform activities** (LeetCode, CodeChef, Codeforces, GFG).

### 🏢 Recruiter Panel
- 💼 Post **jobs and internships** with advanced **filters** for skills, CGPA, and graduation year.
- 📊 Access smart **candidate shortlisting** using AI-driven matching algorithms.
- 🔍 Filter profiles based on **certifications and technical proficiency**.

### 🧑‍💼 Admin Dashboard
- 🧠 Manage accounts for all stakeholders (students, recruiters, staff).
- 🏫 Add and verify **certificates offered by the college**.
- 📈 Monitor placement analytics and student engagement.
- 🧾 Approve or reject job posts, internships, and new users.

### 🤖 AIML-Enhanced Features
- 📋 **ATS Resume Checker**: Evaluates resumes for keyword match, readability, and format compliance.
- 💬 **LinkedIn Maintenance Advisor**: Suggests personalized profile optimization tips using NLP.
- 🔎 **Recommendation Engine**: Recommends jobs and internships based on skill patterns and project data.

***

## 🧩 Tech Stack

| Category | Technology |
|-----------|-------------|
| **Frontend** | Angular, HTML5, CSS3, TypeScript, Bootstrap |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |
| **AI/ML Integration** | Python (Flask/FastAPI microservice), scikit-learn, NLP models |
| **Deployment** | Docker, NGINX, Oracle Cloud / AWS EC2 |
| **Version Control** | Git & GitHub |

***

## ⚙️ Architecture Overview

```
            ┌─────────────────────────────┐
            │         Angular UI          │
            │ (Dashboard, Forms, Filters) │
            └─────────────┬───────────────┘
                          │ REST API Calls
            ┌─────────────┴───────────────┐
            │        Express Server       │
            │   (Routing & Auth Logic)    │
            └─────────────┬───────────────┘
                          │
               ┌──────────┴──────────┐
               │  MongoDB Database   │
               │ (Users, Jobs, Data) │
               └──────────┬──────────┘
                          │
               ┌──────────┴──────────┐
               │     AI/ML Engine    │
               │ (Resume + LinkedIn) │
               └─────────────────────┘
```

***

## 🧭 How It Works

1. **Students** create accounts and upload resumes.
2. **AIML services** evaluate the resumes, provide ATS scores, and generate actionable insights.
3. **Recruiters** post opportunities that appear in filtered job feeds.
4. **Admins** oversee platform integrity and manage institutional data.
5. **AI layer** continuously improves recommendations using feedback loops and placement outcomes.

***

## 🧰 Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/CareerTrail.git

# 2. Navigate to the backend directory and install dependencies
cd backend
npm install

# 3. Start the backend server
npm run start

# 4. Navigate to the frontend directory and install dependencies
cd ../frontend
npm install

# 5. Run the Angular app
ng serve

# 6. (Optional) Launch AI microservice
cd ../ai-engine
python app.py
```

Access the app at **http://localhost:4200/**.

***

## 📊 AIML Modules
| Module | Description | Technologies |
|---------|--------------|--------------|
| **Resume Tracker** | Analyzes resumes for ATS score & gives structured suggestions | NLP, Regex Parsing, scikit-learn |
| **LinkedIn Advisor** | Uses text analysis to offer personalization insights | spaCy, Sentiment Analysis Tools |
| **Job Matcher** | Predicts best-fit openings based on student profile vectors | Decision Trees, TF-IDF Matching |

***

## 🧠 Future Enhancements
- 🔐 OAuth integration with Google/LinkedIn.
- 📞 AI chatbot for interview prep and career FAQs.
- 📱 Progressive Web App (PWA) support.
- 🧭 Dynamic graph analytics for job trends and success ratios.

***

## 🎨 UI Highlights
- Responsive dashboard built with **Angular + Bootstrap**.
- Dark/light mode toggle for modern interface.
- Interactive charts powered by **Chart.js** for placement analytics.


***

## 🧑‍🏫 Authors & Credits

Developed by **CareerTrail Team** from *Parul University*  
Passionate about connecting **students, opportunities, and intelligence** through AI-driven placement systems.

***

## 📜 License

This project is licensed under the **MIT License** – free to use, modify, and share.

***
