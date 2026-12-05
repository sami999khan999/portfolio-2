<div align="center">

<img src="public/logo.svg" width="96" alt="">

# Sami Khan, Portfolio

**My developer portfolio, in a light and a dark theme.**

A home page that introduces me, my skills and recent work, a projects page filtered by category, and a contact form that sends email straight from the browser. Next.js with Tailwind CSS and shadcn/ui.

![Next.js](https://img.shields.io/badge/Next.js-14-1a1b26?style=for-the-badge&logo=nextdotjs&logoColor=c0caf5&labelColor=292e42) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-shadcn-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-1a1b26?style=for-the-badge&logo=framer&logoColor=bb9af7&labelColor=292e42) ![EmailJS](https://img.shields.io/badge/EmailJS-contact-1a1b26?style=for-the-badge&labelColor=292e42)

<sub>One of my portfolios &nbsp;·&nbsp; **portfolio-2** (this repo) &nbsp;·&nbsp; [portfolio-3](https://github.com/sami999khan999/portfolio-3) &nbsp;·&nbsp; [portfolio-os](https://github.com/sami999khan999/portfolio-os)</sub>

[**Live demo**](https://sami-portfolio-two.vercel.app) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Three pages, all content in one file.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Home</b><br><sub>A hero with my resume, count-up badges, an about section with tabs, recent work and services.</sub></td>
    <td width="33%" align="center" valign="top"><b>Projects</b><br><sub>Every project as a card, filtered by tabs: all, Next.js, React.</sub></td>
    <td width="33%" align="center" valign="top"><b>Contact</b><br><sub>A form sent with EmailJS, with toasts for success or failure.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Light and dark</b><br><sub>A theme toggle in the header, with next-themes.</sub></td>
    <td align="center" valign="top"><b>Motion</b><br><sub>Scroll animations, page fades, a scroll-progress bar and an animated active link.</sub></td>
    <td align="center" valign="top"><b>Content in one place</b><br><sub>Info, skills, services, projects and links all in <code>lib/data.js</code>.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">No environment variables needed.</p>

```sh
git clone https://github.com/sami999khan999/portfolio-2.git
cd portfolio-2
npm install
npm run dev          # http://localhost:3000
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm run dev      # dev server
npm run build    # production build
npm run lint     # ESLint
```

```
app/             home, projects, contact, the page transition
components/      hero, about, work, services, nav, form, theme toggle
lib/data.js      everything the pages show
public/          images and the resume
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Sami Khan, Portfolio</h3>
<p align="center"><a href="#sami-khan-portfolio">Back to top</a> &nbsp;·&nbsp; <a href="https://sami-portfolio-two.vercel.app">Live demo</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>
