# ArenaView

Sit in the seat before you buy it.

ArenaView is a portfolio demo of a stadium ticketing experience. You pick a seat in a 3D stadium, the camera drops to eye level, and you see the view from that seat along with its price, availability and reviews from guests who sat there.

**Live demo:** https://YOUR-USERNAME.github.io/arenaview/

## What is in here

| Path | What it is |
|---|---|
| `index.html` | Landing page: intro, scroll effects, events, arenas, ticket wallet and review wall |
| `demo/index.html` | The 3D demo arena (Three.js). About 23,000 instanced seats, a crowd that can block your view, heatmaps by availability, price and view quality |

There is no build step and no backend. Each page is one self-contained HTML file.

## Run it locally

Open `index.html` in a browser. Or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What is real and what is mocked

- The stadium is generated from code. It is a **simulated demo venue**, not a real stadium.
- Seats, prices, sold status, events and reviews are generated or hard-coded demo data.
- The venues on the landing page other than the Demo Arena are real, famous stadiums used only for a "notify me" list. This project is not affiliated with any of them and has no seat view for them.
- Events you add, reviews you post and "notify me" signups are saved in your browser (`localStorage`) only.

## How the 3D demo works

- Seats are placed on a rounded-rectangle bowl, evenly spaced by arc length, across three tiers.
- All seats are drawn with one `InstancedMesh`, so the whole stadium is a single draw call.
- View quality is computed from distance to the pitch, viewing angle and obstructions (rails, pillars, heads in front).
- Every sold seat has a person in it. Their heads can block your sightline, so the view comes from geometry, not a stock image.

## Roadmap to a real product

1. Backend with Postgres for events, seats, bookings and reviews.
2. Seat holds in Redis with a 10-minute expiry, plus a unique constraint on `(event_id, seat_id)` so a seat cannot be double-booked.
3. Live seat status over WebSockets.
4. Verified reviews: only users with a completed booking for that exact seat can review it.
5. A venue config format and a `TicketingProvider` interface, so a real venue can be added with a config file and an adapter instead of new code.
6. Real layouts from venue CAD/BIM data.

## Deploy

See the steps in the project chat, or: push to GitHub, then Settings > Pages > Deploy from branch `main`, folder `/ (root)`.

## Tech

Plain HTML, CSS and JavaScript. Three.js r128 (from cdnjs) for the 3D view. Google Fonts: Bricolage Grotesque and Instrument Sans.

## License

MIT. See `LICENSE`.
