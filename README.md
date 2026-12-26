# Fitness Club

A responsive single-page website for a gym, built with React and animated with Framer Motion.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-6-0055FF?logo=framer&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

**[Live demo](https://fitness-club-vert.vercel.app/)**

![Landing page](docs/screenshot.png)

## Features

- Hero section with animated counters and floating stat cards
- Training programme cards and three membership plans
- Testimonial carousel
- Email sign-up form sent through EmailJS
- Smooth-scroll navigation with a collapsible menu on small screens

## Tech stack

React 18 (Create React App), Framer Motion, react-scroll, react-icons, number-counter, EmailJS, plain CSS.

## Getting started

```bash
git clone https://github.com/pradeep02712/Fitness_Club.git
cd Fitness_Club
npm install
npm start
```

The site opens at `http://localhost:3000`. Create a production build with `npm run build`.

### Email form

`src/components/Join/Join.jsx` contains the EmailJS service, template and public key. Replace them with your own before reusing the project.

## Project layout

```text
src/
├── components/   Hero, Programs, Reasons, Plans, Testimonials, Join, Footer
├── data/         Programme, plan and testimonial content
├── assets/       Images and icons
└── App.js        Page composition
```

Content changes (plans, programmes, testimonials) only require edits in `src/data/`.

## Notes

This is a front-end practice project. Prices, statistics, testimonials and partner logos are placeholder content, and brand logos belong to their owners. The layout and sample copy follow a widely used "Fit Club" React tutorial design.
