# Nancy Rana — Personal Portfolio

A responsive, single-page personal portfolio built with React, TypeScript, and Tailwind CSS. The site presents a professional introduction, skills, selected projects, experience, education, certifications, and contact information in a soft pink visual theme with light and dark modes.

**Live portfolio:** https://portfolio-nancyrana1s-projects.vercel.app/

## Website Sections

- **Hero:** Introductory section with profile details and navigation to key content.
- **About:** Personal background and professional interests.
- **Skills:** Programming languages, web technologies, tools, and technical concepts.
- **Projects:** Selected projects with technology tags and links to source code and demos.
- **Experience:** Work experience and internships, with expandable details.
- **Education:** Academic background.
- **Certifications:** Certifications and related activities.
- **Contact:** Contact details and a message form.
- **Shared UI:** Responsive navigation, light/dark theme switching, footer, and scroll-to-top control.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Icons | Lucide React |
| Backend / data service | Supabase |
| Serverless function | Supabase Edge Functions (Deno) |
| Database | Supabase / PostgreSQL |
| Code quality | ESLint, TypeScript |
| Deployment | Vercel (live portfolio URL) |

The repository also includes `@emailjs/browser` as a dependency. The current contact form implementation uses a Supabase Edge Function.

## Contact Form Architecture

The contact form sends a name, email address, and message to the Supabase Edge Function at:

`/functions/v1/contact-form`

The function validates required fields and inserts submissions into the `contact_submissions` table. A SQL migration creates the table and enables Row Level Security (RLS), allowing anonymous inserts while restricting reads to authenticated users.

The frontend uses these environment variables:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

The Edge Function uses server-side Supabase environment variables, including `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. Never expose the service-role key in browser code or commit it to the repository.

## Project Structure

```
MY-PORTFOLIO/
├── public/                       # Static images and project artwork
├── src/
│   ├── components/               # Reusable portfolio sections and UI
│   ├── context/                  # Theme context (light/dark mode)
│   ├── data/                     # Portfolio content and project data
│   ├── App.tsx                   # Main page composition
│   ├── main.tsx                  # React application entry point
│   └── index.css                 # Global styles
├── supabase/
│   ├── functions/
│   │   └── contact-form/         # Contact form Edge Function
│   └── migrations/               # Database schema and RLS policies
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Nancyrana1/MY-PORTFOLIO.git
cd MY-PORTFOLIO
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Supabase

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Configure the Supabase project and deploy the `contact-form` Edge Function. Apply the SQL migration in `supabase/migrations/` to create the contact submissions table and its RLS policies. Set the service-role key as a Supabase Edge Function secret only; do not place it in the `.env` variables prefixed with `VITE_`.

### 4. Start the development server

```bash
npm run dev
```

Vite prints a local URL in the terminal, usually `http://localhost:5173/`.

## Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run the TypeScript application type check |

## Updating Portfolio Content

Most portfolio content is maintained in `src/data/`:

- `personalInfo.js` — profile and contact information
- `skills.js` — skills and technical concepts
- `projects.js` — project descriptions, images, technology tags, and links
- `experience.js` — work and internship entries
- `education.js` — academic details
- `certifications.js` — certifications and activities

Update the relevant data file to change the information displayed by the components.

## Deployment

The published portfolio is linked above. For a new deployment, build the project with `npm run build` and deploy the generated `dist/` directory to a static hosting provider such as Vercel. Configure the Supabase environment variables in the hosting provider's project settings.

## Security & Privacy Notes

- Frontend variables prefixed with `VITE_` are included in the client bundle. Use only the Supabase anon/publishable key there.
- Keep `SUPABASE_SERVICE_ROLE_KEY` server-side as a Supabase Edge Function secret.
- Review and test database RLS policies before handling real contact submissions.
- Contact messages include personal information such as names and email addresses; handle stored submissions appropriately.

## Purpose

This portfolio is a central place to present projects, technical skills, learning, and professional experience, and to make it easier for visitors and potential collaborators to get in touch.
