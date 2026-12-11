# Nyazura Surgery — website and staff portal

Static site, no build step.

| File | Who uses it |
|---|---|
| `index.html` | Patients — the public website; bookings go to Supabase |
| `staff.html` | Reception / PA / doctor — sign in to see and manage bookings (not linked from the site) |
| `support.js` | Page runtime — must stay beside the HTML files |
| `img/` | Practice photography (web-optimised) |

## Backend
Supabase project **NYAZURA WEBSITE** (`appointments` table, row-level security on):
- the public can only **insert** a booking
- signed-in staff can **read** and **update** bookings

Both pages already contain the project URL and the public *anon* key. That key is meant to be public;
the security rules above decide what it can do. **Never** put the `service_role` key in this repository.

Staff accounts are created in Supabase → Authentication → Users. Public sign-ups must stay **off**.

## Run locally
Serve the folder (do not double-click the file): `python3 -m http.server 8000`, then open
`http://localhost:8000` and `http://localhost:8000/staff.html`.

## Publish
Any static host works: GitHub Pages, Netlify, Vercel, Cloudflare Pages. Keep the staff page private
(do not link it; ideally use its own sub-domain such as `staff.nyazurasurgery.co.zw`).
