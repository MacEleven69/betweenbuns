# Between Buns: notes for agents

Daily browser game, live at https://betweenbuns.io. Pushing to `main` publishes it (GitHub Pages).

## The leaderboard lives in another game's database

Scores are stored in the Supabase project named "ASH", the live backend of Ashwake, a separate game (repo `MacEleven69/forclaudegame`). When working on Between Buns, only touch:

- the `betweenbuns` schema
- the functions `public.bb_submit_score` and `public.bb_board`

Never change, move or drop anything else there. Everything else belongs to Ashwake and holds real players' data. Resetting, pausing, restoring or deleting the ASH project affects both games. Check with the owner first.

Only the publishable key belongs in this repo. It is public by design. Never commit a secret or service role key.
