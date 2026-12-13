# Smart City Management System

Static website: a single `index.html` (HTML + CSS + JavaScript). No build step, no server.

## Deploy on GitHub Pages
1. Create a new public repository on GitHub (e.g. `smart-city`).
2. Upload `index.html` and `README.md` (Add file -> Upload files -> Commit).
3. Settings -> Pages -> Source: "Deploy from a branch" -> Branch `main`, folder `/ (root)` -> Save.
4. After about a minute open `https://<your-username>.github.io/smart-city/`.

## Login
- Citizens: "Login / Register" in the navbar (name, email, 10-digit mobile, password 8+ characters).
  Report, Dashboard, Alerts and Profile need login; Home, City Map, Track, Departments, About and Contact are public.
- Admin (demo): `admin@smartcity.gov` / `Admin@123`

## Features
- Home with hero banner, animated statistics (counted from stored complaints), category cards, latest issues
- Report form: category, department (or auto), description, address, city, tap-the-map location, optional photo, date/time, priority; unique ID `SC-xxxx`; duplicate warning
- Track by ID with a 4-step progress bar and timeline; search + filter by status, category and date range
- City Map: schematic zone map with category-coloured markers, filters, tap a marker for details
- Alerts (notification center) with unread badge; Dashboard; Profile (edit name/mobile) with complaint history
- Admin: status/department updates, notify citizen, delete (2-step), search/filter, CSV download, status donut, 7-day trend, category and department analytics
- Dark/light mode (remembered), mobile menu, glass cards, animations

## Limitations (please read)
- Data is stored in each visitor's own browser (localStorage). Different browsers/devices do not share users or complaints.
- Login is client-side only: fine for a college demo, not for real citizen data.
- The map is a schematic zone map, not a real street map. Photos are shrunk and stored in the browser (a full browser store can reject a save; the app then says "Not saved").
- Statistics are counted from stored data; nothing here is real-time across users.
- For a shared database, replace the small storage layer at the top of `index.html` with Supabase or Firebase.
- Demo complaints are marked DEMO.
