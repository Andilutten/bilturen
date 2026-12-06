# Bilturen — notes for working on the code

Single file: `index.html` (HTML + CSS + one script, three.js r128 and PeerJS from CDNs).
Audience: girls aged 5 and 7. The 5-year-old cannot read: prefer pictures/icons over text,
speak messages aloud via `say()`. Landscape on tablets is the main target.

Script layout (search for the section comments):
- `INSTÄLLNINGAR` — data-driven world: `WORLD`, `ROAD`, `BUILDINGS` (with `type`, optional `owner`, `face`),
  `AREAS`, `CARS`, `PLAYERS`, speeds. New content usually = a row here + a builder function.
- `BUILD_TYPES` / `AREA_TYPES` — builders per building/area type. `animators` for anything that moves.
- `LOOK_OPTIONS` / `LOOK_COLORS` / `HAIR` / `EXTRA` — avatar customisation (`makeAvatar(look)`).
- `FURNITURE` / `FURN_BUILD` — furniture for the house interiors (rooms live far away at x≈1100).
- `liv i staden` — NPC cars, walkers, farm animals, birds.
- `spela tillsammans` — multiplayer. `players` holds local + remote; each local player has a
  `control()`; remotes are driven by `applyPresence()`. Transport: claude.ai `room` when available,
  otherwise PeerJS with ids `bilturen-<FAMILY_CODE>-<name>`.
- Saved per device in localStorage: `bilturen-looks`, `bilturen-rooms`.

Keep text in Swedish for the kids.
