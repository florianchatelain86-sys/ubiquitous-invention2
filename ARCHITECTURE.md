# Project Architecture

## Tech Stack
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Icons**: React Icons

## Directory Structure

### `src/app`
Contains the application routes and pages (App Router).
- `page.tsx`: Homepage.
- `layout.tsx`: Root layout including Navbar and Footer.
- `annuaire/`: Directory for services (doctors, lawyers, etc.).
- `bons-plans/`: Deals and offers.
- `emploi/`: Job listings and resources.
- `evenements/`: Events calendar.
- `visa/`: Visa and immigration information.

### `src/components`
Reusable UI components.
- `Navbar.tsx`: Main navigation bar.
- `Footer.tsx`: Site footer.
- `LanguageSelector.tsx`: Component for switching languages.
- `PartnershipCarousel.tsx`: Carousel for partners/schools.

### `src/contexts`
Global state management.
- `LanguageContext`: Manages the application language state (French/English).

### `src/hooks`
Custom React hooks.
- `useLanguage`: Hook to access language context.

### `src/lib`
Utility functions and shared logic.

### `src/types`
TypeScript type definitions.
