# CarPool CEUTEC | University ride scheduling

Academic web application connecting campus passengers and drivers. The project uses React and Firebase to model ride scheduling and role-specific experiences.

## Features

- Passenger profiles, driver directory and available time slots.
- Booking capacity validation; scheduled, completed and cancelled ride states.
- Driver dashboard with availability, profile editing and ride management.
- Firebase Authentication and Firestore data synchronization.
- Driver approval workflow, document upload and administrator functionality as described in the original project.
- Responsive interface and optional WhatsApp contact links.

## Stack

React 19, Vite, React Router, Bootstrap, React Icons, Firebase Authentication, Firestore and Storage. Supabase configuration is also present in the project.

## Run locally

```bash
npm ci
npm run dev
npm run lint
npm run build
```

Configure your own authorized development project through local environment variables. Firebase configuration uses VITE_FIREBASE_*; the repository also references VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY and VITE_SUPABASE_BUCKET. Use synthetic accounts and never real passenger data. A proposed environment cleanup is tracked in [PR #10](../../pull/10).

## Data model

- usuarios: passenger profile and role.
- conductores: driver profile, capacity, schedules and approval status.
- viajes: passenger and driver references, booking date/time and status.
- pasajeros: legacy collection retained for compatibility.

## Suggested demo

Create a synthetic passenger profile, select a driver and time slot, book a ride, inspect the passenger's ride list, and validate the driver dashboard and cancellation behavior.

## Roadmap

Push notifications, dynamic pricing and offline synchronization are proposed improvements, not completed features. Review security rules and deployment configuration before hosting or using real data. See LICENSE for terms.
