# YALI Network Nigeria Summit 2026

Registration, ticketing and sponsorship platform for the YALI Network Nigeria Summit, a national civic summit on AI and digital innovation.

**Live site:** [summit-connect-flow.vercel.app](https://summit-connect-flow.vercel.app)

## What it does

**For attendees**
- Step-by-step registration with online payment through Paystack
- Digital ticket with a QR code, also sent by email
- Personal area for ticket, agenda, hackathon entry, networking and payments

**For sponsors and partners**
- Sponsorship page and enquiry form

**For organisers**
- Admin area for registrations
- Ticket check-in by scanning QR codes

The programme covers seven tracks: health, agriculture, education, fintech, energy, governance and the creative economy.

## Tech stack

| Area | Tools |
|---|---|
| Framework | TanStack Start, React 19, TypeScript, Vite |
| Styling | Tailwind CSS, Radix UI, Framer Motion |
| Forms | React Hook Form, Zod |
| Data and sign-in | Supabase (PostgreSQL, Auth) with row-level security |
| Payments | Paystack |
| Email | Resend |
| Hosting | Vercel |

## How it is organised

```
src/routes/               Public pages, attendee area and admin area
src/components/register/  Registration steps
src/lib/                  Server functions for registrations, tickets and enquiries
supabase/migrations/      Database schema and access rules
```

## Run it locally

You need [Bun](https://bun.sh).

```bash
bun install
bun run dev
```

Create a `.env` file with:

| Variable | Used for |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase in the browser |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Supabase on the server |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only database access. Never expose this in the browser. |
| `RESEND_API_KEY` | Ticket emails |
| `PUBLIC_SITE_URL` | Links inside emails |

## Credits

Designed and built by [Digital Creatives Hub Ltd](https://www.digitalcreativeshubltd.com/our-work).
