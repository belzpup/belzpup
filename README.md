# Hi, I’m Jigs! 👋

Welcome to my GitHub! I’m a full stack developer who builds web apps for court booking, tournaments, point-of-sale, and school content management.

[View my portfolio](https://jigs-portfolio.vercel.app/) to try interactive demos of my AI-assisted development work, including court booking, POS receipts, campus news layouts, and checkout.

## 🚀 About Me

- 💻 I build responsive interfaces with React, Vue.js, and Tailwind CSS, and write backend APIs with FastAPI and Laravel.
- 🎓 I’ve led live client walkthroughs to show staff how to use new features in their day-to-day work.

If you’re new here, [take a look at my projects](#projects). CamSur Pickleball is a good place to start if you’d like to see how I bring live updates, scheduling, and booking together.

## Projects

### [CamSur Pickleball Platform](https://pickleball.camsur.com/)

Built round-robin and knockout scheduling for singles and doubles. Staff can assign players or teams to brackets, change opponents, and move matches between courts and time slots. Players can view schedules and standings. I also added live court availability, reservation conflict checks, and real-time registration and payment-proof updates.

### [Pili Grove Point-of-Sale System](https://piligrovepos.plgucamsur.com/)

Built cashier transaction history, official receipt number validation, and printable receipts. Extended Excel reports to cover online sales and player logs, and added live activity updates.

### GMVCC School Content Management System

Implemented campus-based admin permissions and media uploads. Added paginated news across five campuses and connected admissions and program pages to CMS data.

### [VisitCamSur Booking Platform](https://book.visitcamsur.com/en)

Built event pages and reusable FAQs supporting six locales. Added page metadata and XML sitemap coverage for Camarines Sur tourism content, and improved payment-method selection at checkout.

## Tech Stack

<img src="https://skillicons.dev/icons?i=js,ts,html,css,react,vue,tailwind,py,fastapi,php,laravel,mongodb&amp;perline=7" width="300" alt="JavaScript, TypeScript, HTML, CSS, React, Vue.js, Tailwind CSS, Python, FastAPI, PHP, Laravel, and MongoDB" />

- **Frontend** — JavaScript, TypeScript, React, Vue.js, Inertia.js, HTML, CSS, Tailwind CSS
- **CSS and layout** — Responsive breakpoints, CSS Grid, Flexbox, transitions, animations, and print styles
- **Backend and APIs** — Python, FastAPI, PHP, Laravel, REST APIs, WebSockets, Postman
- **Databases** — MongoDB, MySQL, MariaDB
- **Development tools** — Git, GitHub Desktop, Docker, GitHub Copilot, Cursor
- **Cloud storage** — AWS (Amazon S3)

## 🌱 Currently Exploring

- 📱 **Mobile app development** — Learning Dart and exploring how Flutter uses it to build mobile interfaces.

## Frontend and UI/UX highlights

- **CamSur Pickleball** — Adapted the navigation and landing page for phones and desktops using Tailwind breakpoints and Flexbox. Built an animated tournament carousel and added field focus and validation to the registration wizard.
- **Pili Grove POS** — Styled a printable receipt with custom typography, aligned transaction details, and CSS rules that limit printing to the receipt.
- **GMVCC School CMS** — Built a responsive CSS Grid layout for featured news and a campus gallery with slide transitions and screen-reader labels for navigation controls.
- **VisitCamSur Booking** — Styled checkout buttons for mobile and desktop, showed localized guidance when a payment method was missing, and disabled submission until one was selected.

## Backend and server highlights

- **CamSur Pickleball** — Built FastAPI endpoints backed by MongoDB for tournament registration, payment proofs, and court reservation conflict checks. Used WebSockets for live updates and integrated Amazon S3 for gallery, shop, and tournament images. The API returns cacheable S3 or CDN URLs so browsers can load images directly. The Docker Compose setup runs the API with Uvicorn.
- **Pili Grove POS** — Built FastAPI and MongoDB workflows for cashier transactions, receipt validation, and reporting. Used openpyxl for Excel exports and WebSockets for live activity updates. The deployment configuration uses Uvicorn and includes an Nginx reverse proxy for API and WebSocket traffic.
- **GMVCC School CMS** — Used Python, FastAPI, and MongoDB for campus-scoped admin permissions, media uploads, and paginated CMS news. The backend runs with Uvicorn.
- **VisitCamSur Booking** — Built PHP and Laravel backend features for event data fetching and caching, localized content, and XML sitemap generation. Used Laravel Sail with Docker Compose and MySQL for local development.

## How I work

I use Figma mockups and user stories to clarify what clients need, then track the work in ClickUp during Agile sprints. I use GitHub Copilot and Cursor to assist development, test changes on staging, and deploy after client approval.

I use Postman to reproduce REST API errors and verify status codes and response data before wiring endpoints into the frontend. I use GitHub Desktop for day-to-day Git branch and commit work.

In live client training, I use mockups and realistic scenarios to demonstrate workflows, answer questions, and clear up confusing steps. I bring recurring questions and feedback into sprint retrospectives so the team can identify what to improve next.
