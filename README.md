# Oracle Red Bull Racing — Website Concept

A multi-page recreation of the Oracle Red Bull Racing website, covering the team, its cars, and a merchandise shop with account sign-in and product reviews.

This is a practice project and is not affiliated with Oracle Red Bull Racing. Brand names, logos, and photos belong to their owners.

**Live site:** [company-website-rbr.vercel.app](https://company-website-rbr.vercel.app/)

![Home page](public/imgAssets/readme-preview.png)

## Tech Stack

- [Next.js](https://nextjs.org) 16 (App Router)
- [React](https://react.dev) 19 with the React Compiler
- [TypeScript](https://www.typescriptlang.org)
- [Tailwind CSS](https://tailwindcss.com) 4 and [shadcn/ui](https://ui.shadcn.com)
- [Auth.js](https://authjs.dev) (NextAuth v5) for sessions
- [Backendless](https://backendless.com) for user accounts and reviews
- [React Hook Form](https://react-hook-form.com) with [Zod](https://zod.dev) validation
- [Zustand](https://zustand.docs.pmnd.rs), [Axios](https://axios-http.com), and [react-hot-toast](https://react-hot-toast.com)
- [Poppins](https://fonts.google.com/specimen/Poppins) via `next/font`

## Features

- Home page with video highlight cards (visual only, no video playback), driver standings, a Grand Prix banner, shop preview, and sponsors.
- Team page with drivers and team culture, plus paginated department pages (engineering, logistics, marketing, powertrains, production) filled with sample data from [randomuser.me](https://randomuser.me).
- Cars page showcasing the RB16 to RB21.
- Shop with product and new-arrival carousels.
- Product page for the Brazilian GP cap, where reviews can be read and written.
- Sign up and sign in with email and password.
- Responsive layout for phones and desktops.

## Getting Started

Requires Node.js 20.9 or later.

Create a `.env.local` file in the project root. Auth.js needs a secret to sign session tokens; you can generate one with `npx auth secret`.

```bash
AUTH_SECRET=your-random-secret
```

Then install and run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To check a production build:

```bash
npm run build
npm run start
```

When running the production build outside Vercel, also set `AUTH_TRUST_HOST=true`.

## Project Structure

```
src/
  app/          Pages and their page-specific components
  components/   Shared components (Navbar, Footer, ...) and ui/ primitives
  stores/       Zustand store
  types/        TypeScript types
  lib/, utils/  Class name helper and font setup
public/
  imgAssets/    Photos, logos, and the README preview image
```

Page content such as products, standings, and car data is written directly in the components.

## Contact

- LinkedIn: [linkedin.com/in/chessstaa](https://www.linkedin.com/in/chessstaa/)
- GitHub: [@chessstaaa](https://github.com/chessstaaa)
