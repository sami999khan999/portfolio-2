<div align="center">

# Sami Khan — Portfolio

**A personal developer portfolio built with Next.js, Tailwind CSS and shadcn/ui, with a light and a dark theme.**

![Next.js](https://img.shields.io/badge/Next.js-14.1-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?logo=framer&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## About

My personal portfolio site: a home page that introduces me, my skills and recent work, a filterable projects page, and a contact page whose form sends email straight from the browser through EmailJS. It uses the Next.js App Router, shadcn/ui components on Radix UI, and scroll and page-transition animations.

## Features

- **Home** (`app/page.jsx`) — Hero with a resume download and social links, animated count-up badges, an About section with tabs (Personal Info, Qualification, Skills), a Swiper carousel of the latest projects, a Services section and a call to action.
- **Projects** (`app/projects/page.jsx`) — every project as a card, filtered by category with tabs ("all projects", Next js, React).
- **Contact** (`app/contact/page.jsx`) — contact details and a form (name, email, message) sent with `@emailjs/browser`, with toast notifications for success or failure.
- **Light / dark theme** — `next-themes` with a toggle in the header.
- **Navigation** — sticky header that changes on scroll, animated underline on the active link (Framer Motion), and a slide-in sheet menu on mobile.
- **Animations** — AOS scroll animations, a fade-in page transition and a scroll-progress bar on the right edge (`app/template.jsx`, `hooks/useScrollProgress.jsx`), and a top loading bar (`nextjs-toploader`).
- **Content in one place** — personal info, qualifications, skills, services, projects and social links all live in `lib/data.js`.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router), React 18 |
| Styling | Tailwind CSS 3, `tailwindcss-animate` |
| UI components | shadcn/ui on Radix UI (dialog/sheet, tabs, label, slot), lucide-react, react-icons |
| Animation | Framer Motion, AOS, react-countup, Swiper |
| Forms | EmailJS (react-hook-form and zod are installed) |
| Theming | next-themes |
| Notifications | react-hot-toast |
| Font | Outfit (`next/font/google`) |

## Project structure

```text
portfolio_2/
├── app/
│   ├── layout.jsx         # theme provider, header, footer, toaster, top loader
│   ├── template.jsx       # page fade-in and scroll-progress bar
│   ├── page.jsx           # home page sections
│   ├── projects/page.jsx  # filterable project grid
│   └── contact/page.jsx   # contact details and form
├── components/            # Hero, About, Work, Services, Cta, Form, Nav, …
│   └── ui/                # shadcn/ui components
├── hooks/useScrollProgress.jsx
├── lib/data.js            # all site content (skills, projects, socials…)
└── public/                # images, icons and the resume PDF
```

## Getting started

**Prerequisites:** Node.js 18+ and npm.

```bash
git clone https://github.com/sami999khan999/portfolio.git
cd portfolio
npm install
npm run dev        # http://localhost:3000
```

Build and run for production:

```bash
npm run build
npm start
```

No environment variables are needed. The EmailJS service, template and public key are set inside `components/Form.jsx`: change them there to send the contact form to your own EmailJS account. To make the site your own, edit `lib/data.js` and the images in `public/`.

## Status

Finished personal portfolio. The Reviews section exists (`components/Reviews.jsx`) but is turned off on the home page, and some texts (contact page intro, hero description) are still placeholder copy.
