<div align="center">

# iRave 2.0 — The Oblee Edition

### One night. Zero quiet moments.

A high-energy event landing page created for Jah' Ent's iRave 2.0 experience in Ibadan.

</div>

---

## About the project

iRave 2.0 — The Oblee Edition is an event website concept built to give attendees one place to discover the event, explore the programme, compare ticket options and find essential venue information.

The interface uses a bold editorial direction, motion-led section reveals and a day/night theme to reflect the energy of a live music event.

## Experience features

- **Event overview** — event introduction, atmosphere and key information.
- **Interactive programme** — switch between the main-room and after-hours schedules.
- **Ticket options** — Regular Pass, Group of 4 and Table of 4 presentation.
- **Ticket links** — outbound checkout links for Nairaevents and Partyfinder.
- **Event information** — date, venue, opening time and organiser contact details.
- **Frequently asked questions** — expandable answers to common attendee questions.
- **Sponsor showcase** — partner and sponsor logo section.
- **WhatsApp contact** — direct enquiry link to the event team.
- **Theme switcher** — day and night modes, with the visitor's preference remembered.
- **Responsive navigation and motion** — mobile menu and scroll-triggered reveals.

## Event information in this version

| Detail | Information |
| --- | --- |
| Event | iRave 2.0 — The Oblee Edition |
| Organiser | Jah' Ent |
| Date | Saturday, 12 December 2026 |
| Doors open | 8:00 PM |
| Party starts | 9:00 PM |
| Venue | Ibadan North LGA Car Park, opposite Government House, Agodi Gate, Ibadan |

Ticket prices and availability may change. Use the event's ticket-provider pages for current checkout information.

## Technology

- React 18
- TypeScript
- Vite
- Tailwind CSS
- Lucide React

## Run locally

You need Node.js and npm installed.

1. Clone the repository:

   ```bash
   git clone https://github.com/aethertimi-ctrl/rave-template.git
   cd rave-template
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite in your terminal.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check TypeScript types |

## Customising the event

Most event content is maintained in `src/App.tsx`:

- Event copy and schedule
- Ticket names, prices and descriptions
- Ticket-provider URLs
- Sponsor names and logo imports
- Organiser contact details
- FAQ content

The countdown configuration is maintained in `src/Countdown.tsx`. Sponsor artwork is stored in `src/assets/sponsors/`.

Before reusing this project for another event, update the event date, venue, ticket links, prices, organiser contact details, sponsor assets and all event-specific copy. Verify the information with the organiser before publishing.

## Ticket providers

- [Nairaevents — iRave 2.0](https://nairaevents.com/events/irave-2-0-the-oblee-edition)
- [Partyfinder — iRave 2.0](https://app.partyfinder.website/event/1139)

## Project links

- **Source code:** [github.com/aethertimi-ctrl/rave-template](https://github.com/aethertimi-ctrl/rave-template)
- **Developer portfolio:** [aether-timi-portfolio.vercel.app](https://aether-timi-portfolio.vercel.app)

---

<div align="center">

**Designed and developed by Aether Timi**

*Your event. Your energy. A digital experience that sets the tone.*

</div>
