This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Contact form

Create a dedicated Keech Counselling form in SiSH Form Mailer and configure it to
deliver to the counselling inbox. Allow the site origin
(`https://keechcounselling.com`) in SiSH and register the domain on the reCAPTCHA
Enterprise website key configured on that instance.

Set these public variables in `.env.local` for development and in the hosting
environment before building for deployment.

```dotenv
NEXT_PUBLIC_SISH_FORM_ENDPOINT=https://form-mailer.kellenwiltshire.com/api/forms/YOUR_FORM_CODE
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=YOUR_RECAPTCHA_ENTERPRISE_SITE_KEY
```

For local submission testing, allow the local site origin in SiSH and authorize
the local hostname on the reCAPTCHA key. After deployment, submit a test message
and confirm it arrives in the counselling inbox.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
