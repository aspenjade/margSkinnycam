# Aspen Jade's Traveling Cameras

A tiny site for tracking 4 cameras released into LA: a public map, a
per-camera check-in/upload page (what your QR codes point to), and a
password-gated admin page for you.

No build step, no server — just static files + Supabase.

## 1. Set up Supabase (~10 min)

1. Go to https://supabase.com → New project (free tier is plenty).
2. Once it's created, open **SQL Editor → New query**, paste in the
   contents of `schema.sql`, and run it. This creates the tables, the
   storage bucket for photos/videos, and seeds 4 placeholder cameras.
3. Go to **Project Settings → API**. Copy the **Project URL** and the
   **anon public key**.
4. Open `config.js` and paste them in:
   ```js
   window.SUPABASE_URL = "https://xxxxx.supabase.co";
   window.SUPABASE_ANON_KEY = "eyJ...";
   window.ADMIN_PASSWORD = "pick-something-only-you-know";
   ```

## 2. Try it locally

Any static file server works, e.g.:
```
cd camera-project
python3 -m http.server 8000
```
Then open `http://localhost:8000` for the map, and
`http://localhost:8000/admin.html` to edit your cameras.

## 3. Write your camera stories

Go to `/admin.html`, log in with your password, and for each of the 4
cameras:
- Give it a real name
- Write its story/backstory
- Set total frame count (whatever the camera actually holds)
- Set today's starting location (click the little map or type lat/lng)

## 4. Deploy it for real

Easiest option: **Vercel** (free).
1. Push this folder to a GitHub repo.
2. Go to vercel.com → New Project → import the repo.
3. No build settings needed (it's static) — deploy.
4. You'll get a URL like `wandering-cameras.vercel.app`.

Netlify works the same way if you prefer it (drag-and-drop the folder
onto app.netlify.com also works, for zero setup).

## 5. Make the QR codes

Each camera's page is:
```
https://your-domain.com/index.html?cam=camera-1
https://your-domain.com/index.html?cam=camera-2
https://your-domain.com/index.html?cam=camera-3
https://your-domain.com/index.html?cam=camera-4
```
(the slugs match what's in `schema.sql` / what you set in admin)

Generate QR codes for free at https://www.qr-code-generator.com or
https://qrcode.tec-it.com — just paste each URL in. Print small, stick
one on each camera.

## 6. Your daily location update

Once a day, open `/admin.html`, drag the pin (or type coordinates) to
where the camera roughly is, and hit **Save camera**. The map's pin
label turns a soft green for 36 hours after an update, so visitors can
tell which cameras have fresh sightings.

## Notes on scope

- Anyone can submit a check-in or upload — no login required, by
  design, since a stranger on the street needs to use this in ten
  seconds flat.
- The admin password is a soft gate (client-side check), not real
  auth — fine for a small art project, just don't rely on it for
  anything sensitive.
- AirTag locations aren't pullable into a public website (Apple
  doesn't expose Find My data via any API), which is why location is
  a manual daily update rather than live tracking.
