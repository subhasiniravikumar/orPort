# orPort - Portfolio Project Documentation

## 1. Project Summary
This project is a personal portfolio web application for Subhasini Ravikumar, built with Next.js and React. It presents profile details, education, skills, projects, achievements, career goals, and a working contact form backed by API routes.

The app is designed as a modern, single-page style portfolio with smooth scrolling sections, animations, and resume PDF generation.

## 2. Owner and Profile Context
- Name: Subhasini Ravikumar
- Location: Namakkal, India
- Academic Track: B.E. CSE (AIML)
- Interest Areas: AI/ML, Web Development, Quantum Computing, Cloud
- Sports Achievements: University gold medals in weight lifting and cricket

## 3. Main Objectives of the Project
- Showcase personal and academic profile professionally
- Display skills and project work in an interactive format
- Enable visitors to send contact messages through a built-in form
- Provide quick resume download as PDF
- Keep deployment simple on Vercel

## 4. Core Tech Stack
### Frontend
- Next.js 14 (App Router)
- React 18
- CSS (custom global styles)
- Font Awesome (icons)
- Google Fonts (Poppins, Playfair Display)

### UX and Animation Libraries
- AOS (Animate On Scroll)
- Typed.js
- Chart.js

### Utility Library
- html2pdf.js

### Runtime and Tooling
- Node.js 20.x (engine target)
- ESLint + eslint-config-next

## 5. NPM Scripts
- dev: starts local development server
- build: builds production bundle
- start: starts production server
- lint: runs Next.js lint checks

## 6. Application Architecture
The project uses Next.js App Router with:
- app/layout.tsx for global page shell, metadata, external styles/scripts
- app/page.tsx as the primary page composition
- app/components/* for reusable UI sections
- app/api/* for API endpoints

Data flow is simple and direct:
1. User fills Contact Form in UI.
2. Form sends POST request to /api/contact.
3. API validates and stores message in in-memory array.
4. API returns success/failure response.

## 7. Feature Set
### Existing Portfolio Sections
- Hero section
- Personal information
- Education
- Skills with progress indicators
- Projects showcase
- Achievements and certifications
- Interests and goals
- Contact section with form

### Interactive Enhancements Included in the Project
- Dark mode toggle support (feature documentation available)
- Animated statistics counters
- Scroll-triggered animations using AOS
- Typed hero text animation
- Interactive project cards
- Skills visualization support with radar chart capability
- Floating action button shortcuts
- Resume PDF download
- Smooth page transitions and animation effects

## 8. API Endpoints Documentation
### GET /api/health
Purpose:
- Health-check endpoint to verify backend/API availability

Typical Response:
- status: ok
- message: Backend is running

### POST /api/contact
Purpose:
- Submit a contact message

Request Body:
- name (required)
- email (required, valid email format)
- message (required)

Validation Rules:
- All fields must be present
- Email must match standard email pattern

Success Response:
- success: true
- message: Message received successfully
- data: saved message object with id and createdAt

Error Responses:
- 400 for validation failures
- 500 for unexpected server error

### GET /api/contact
Purpose:
- List all contact messages stored in memory during runtime

Response:
- count
- messages array

### GET /api/contact/[id]
Current Status:
- Returns not found (mock response)

### PUT /api/contact/[id]
Current Status:
- Not implemented in demo

### DELETE /api/contact/[id]
Current Status:
- Not implemented in demo

## 9. Contact Form Behavior
Client-side contact form logic includes:
- Local form state handling
- Email format validation before submit
- Loading state while request is in progress
- Success and failure notes shown to user
- Auto-reset of form on successful submission

## 10. Deployment Notes (Vercel)
This project is Vercel-ready with standard Next.js deployment settings.

Recommended setup:
1. Import repository in Vercel.
2. Framework preset: Next.js (auto-detected).
3. Build command: next build.
4. Output: default Next.js output (no custom output directory required).
5. Node version: 20.x.

## 11. Local Development Setup
Prerequisites:
- Node.js 20.x
- npm

Commands:
1. npm install
2. npm run dev
3. Open http://localhost:3000

Production check:
1. npm run build
2. npm run start

## 12. Known Constraints
- Contact messages are stored in memory only; they reset on server restart/redeploy.
- ID-based contact operations (GET by id, PUT, DELETE) are placeholders in current demo.
- One lint warning exists related to custom font loading approach in layout.

## 13. Suggested Next Improvements
- Add persistent database (for example, MongoDB/PostgreSQL)
- Implement full CRUD for /api/contact/[id]
- Add authentication for admin message dashboard
- Move external scripts/styles to optimized loading strategy where possible
- Add unit/integration tests
- Add analytics and monitoring

## 14. Original Project Structure (Reference)
- FEATURES_ADDED.md
- next-env.d.ts
- next.config.js
- package.json
- tsconfig.json
- vercel.json
- app/layout.tsx
- app/page.tsx
- app/api/contact/route.js
- app/api/contact/[id]/route.js
- app/api/health/route.js
- app/components/ContactForm.jsx
- app/components/HeroSection.jsx
- app/components/Navbar.jsx
- app/components/StatsSection.jsx
- app/styles/globals.css
- public/
- src/

## 15. Branch Purpose
This branch is intentionally documentation-only and contains a single file:
- readme.md

It is created to provide complete project details in one place, as requested.
