# SkillBloom

**Your Skills. Your Potential. Your Opportunity.**

*Turn your skills into opportunities.*

SkillBloom is a skills recognition and opportunity platform. It helps people identify their abilities, demonstrate their potential, develop a professional identity and connect with mentors and opportunities.

This repository contains a **front-end prototype**. It runs entirely in the browser, with no backend, database server or external API.

## Table of contents

1. [Who SkillBloom is for](#who-skillbloom-is-for)
2. [Problem statement](#problem-statement)
3. [Objectives](#objectives)
4. [Key features](#key-features)
5. [Technologies used](#technologies-used)
6. [Project structure](#project-structure)
7. [Getting started](#getting-started)
8. [CRUD functionality and data storage](#crud-functionality-and-data-storage)
9. [Responsive design](#responsive-design)
10. [Limitations and future improvements](#limitations-and-future-improvements)
11. [Project vision](#project-vision)

## Who SkillBloom is for

Graduates, unemployed young people, first-time job seekers, beginners, people with practical skills but no formal certificates, informal workers, returning professionals, and anyone seeking mentorship and professional development. Formal employment and certificates are never required. Valuable skills can come from education, work, volunteering, personal projects and everyday experience.

## Problem statement

Many people struggle to access opportunities because they lack formal work experience, recognised qualifications, professional networks or a way to show their practical abilities. SkillBloom aims to make people's skills and potential more visible.

## Objectives

- Recognise skills beyond formal qualifications.
- Help people demonstrate practical abilities.
- Support professional identity development.
- Connect users with mentorship.
- Help users discover relevant opportunities.
- Encourage continuous learning and development.

## Key features

All features below are implemented in this prototype.

| Feature | What it does |
|---|---|
| **Skills Passport** | A personal profile with introduction, education, interests, goals, skills, evidence, and activities (volunteering, projects, achievements, certificates, informal work, employment). Each skill is labelled *self-reported*, or *supported by evidence* once evidence is linked to it. |
| **Practical Skill Challenges** | Six challenges (communication, problem-solving, research, digital skills, teamwork, creativity). Users write a response and mark each complete. Challenges are self-reported and not assessed. |
| **Opportunities** | Six sample listings across internships, entry-level roles, fellowships, returnships, short-term projects and professional development. Keyword search, filters for type, location and work arrangement, a details view, Save, and Apply Now. |
| **Mentors and mentorship** | Six sample mentor profiles with search and filters (industry, expertise, availability), full profile views, and simulated mentorship requests (sign-in required). Visitors can also add their own mentor profile, with a photo. |
| **Dashboard** | After signing in: profile completion, skills and their status, evidence count, challenge progress, saved opportunities, mentorship requests, and up to three suggested opportunities. Suggestions come from simple matching of skill names. |
| **Accounts** | Registration, sign-in and logout with form validation. Simulated, see [Limitations](#limitations-and-future-improvements). |
| **Manager mode** | A demonstration switch on the Opportunities page that lets you add, edit and delete listings. |

## Technologies used

- **HTML5** for page structure.
- **CSS3** for styling, the brand palette and responsive layouts (Grid and Flexbox).
- **Vanilla JavaScript** for page content, interactivity and all logic.
- **localStorage** for data persistence in the browser.
- **Google Fonts (Inter)**, loaded from a CDN, with a system-font fallback.

IndexedDB is **not** used. No framework, backend or paid service is used.

## Project structure

```
skillbloom/
├── index.html          Home
├── how-it-works.html   How It Works
├── opportunities.html  Opportunities
├── mentors.html        Mentors
├── about.html          About
├── signin.html         Sign In
├── register.html       Create account
├── dashboard.html      Dashboard (signed-in users)
├── passport.html       Skills Passport (signed-in users)
├── css/
│   └── style.css       All styles and responsive rules
├── js/
│   └── app.js          Navigation, page content, sample data and all logic
└── README.md
```

Each HTML file is a small shell. `js/app.js` builds the page, navigation and footer. There is no separate image folder.

## Getting started

1. Download the project (green **Code** button, then **Download ZIP** on GitHub) and unzip it.
2. Open the unzipped `skillbloom` folder.
3. Double-click `index.html` to open it in a browser such as Chrome, Edge, Firefox or Safari.

No installation, build step or local server is needed. An internet connection is only used to load the Inter font.

**Publishing:** upload the folder so that `index.html` is at the top level, then use a static host such as GitHub Pages (Settings, then Pages, deploy from the `main` branch root) or Netlify.

**Try it:** create an account on *Get Started*, fill in your Skills Passport, then explore Opportunities, Mentors and the Dashboard.

## CRUD functionality and data storage

| Area | Create | Read | Update | Delete |
|---|---|---|---|---|
| Mentor profiles | Add form with photo | Directory and full profile view | Edit, including replacing or removing the photo | Delete with confirmation |
| Skills Passport | Profile, skills, evidence, activities | Passport page and dashboard | Edit profile, rename skills, edit evidence and activities | Remove entries, or delete the whole passport with confirmation |
| Opportunities (manager mode) | Add form | Listings, search, filters and details | Edit | Delete with confirmation |
| Saved opportunities | Save | Dashboard | n/a | Unsave |
| Mentorship requests | Submit a message | Dashboard | Not available | Not available |

All data is stored in the browser's **localStorage** (keys: `sb_users`, `sb_session`, `sb_data_<email>`, `sb_mentors`, `sb_opps`, `sb_mgr`). Mentor photos are resized to small JPEGs and saved inside the profile record.

Storage limitations:
- Data lives only in the browser and device that created it. It is not shared between visitors or devices.
- Clearing browser data removes it.
- localStorage has a limited size, so photos are compressed.
- If the browser blocks storage, the site keeps data in memory for that page session and says so.

## Responsive design

Layouts adapt with CSS breakpoints at 820px and 560px. On smaller screens the navigation becomes a Menu button, multi-column sections stack, and filters and forms fit the screen. Navigation uses semantic HTML, keyboard-accessible controls, visible focus states and labelled form fields.

Core flows (mentor, opportunity and passport create, read, update and delete) have been checked with automated tests in a simulated browser.



## Project vision

SkillBloom aims to make skills, potential and opportunities more accessible, so that people are recognised for what they can do and not only for where they have worked or what they have been able to certify.
