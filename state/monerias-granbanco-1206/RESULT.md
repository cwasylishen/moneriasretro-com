# Gran Banco Clásico price update

The source update is committed and pushed on the master branch. The repository has no main branch.

Files changed and lines changed:

- `worker.js`: lines 16 and 48.
- `public/index.html`: line 142.
- `public/producto/gran-banco.html`: lines 6, 22, 74, 76, and 78.
- `public/producto/loteria-retro.html`: line 99.
- `public/producto/loteria-chespirito.html`: line 99.
- `public/producto/baraja-chavo.html`: line 99.
- `public/assets/chat.js`: line 15.
- `scripts/catalog.json`: lines 77 and 96.

The grep check across `public/`, `worker.js`, and `scripts/` found no remaining `18.500`, `18,500`, or `18500` matches. The `design/` and `reviews/` archives were not changed.

Commit hash: `ab9f7c4`.

Deploy version id: blocked. `npx wrangler deploy` refused with: `REFUSE: direct production deployment has no identifiable Worker`.

Live cache-busting checks, captured before deployment:

| URL | `19.000` count | `18.500` count | `19000` count |
| --- | ---: | ---: | ---: |
| `https://moneriasretro.com/?cb=20261206` | 0 | 2 | 0 |
| `https://moneriasretro.com/producto/gran-banco?cb=20261206` | 0 | 4 | 0 |
| `https://moneriasretro.com/assets/chat.js?cb=20261206` | 0 | 0 | 0 |

The live site still serves the old deployment because the requested production deploy was blocked. No deploy version id is available.
