# SecureLife Fincorp

Marketing site for SecureLife Fincorp, a financial-services brand. The layout metadata describes it as "A perfect insurance plan created just for you."

## Features

- Home page with hero, expertise, services, about, blog, testimonials, and FAQ
- About, contact, and services pages (`/about`, `/contact`, `/services`, `/services/[slug]`)
- Service copy for personal financial planning, business financial planning, insurance, and tax and investment options
- Contact form that posts to `/api/contact` and sends mail with Nodemailer over Gmail SMTP
- Light and dark theme (`next-themes`)

## Stack

- Next.js 16 (App Router) and React 19
- TypeScript
- Tailwind CSS 4
- Nodemailer
- Lucide

## Getting started

Use Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The pages render without email credentials. To send contact inquiries, set these in `.env.local`:

```bash
EMAIL_USER=
EMAIL_PASS=
```

`EMAIL_PASS` is a Gmail app password for the account in `EMAIL_USER`.
