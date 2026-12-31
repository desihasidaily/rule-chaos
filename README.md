# RULE CHAOS
Free playable arcade game. Add one crazy rule, survive, share challenge link.
Live: https://desihasidaily.github.io/rule-chaos/
Single-file HTML5 canvas physics, 32 stackable rules, modes: Chaos/Daily/Friend/Revenge/Endless/Practice/Spectator ghost replay.
Challenge links encode seed+rules+creators in URL (no account needed). Profile/XP/streak/skins/leaderboard are local-device honest data; global backend is a future integration point (Supabase schema can mirror profile/board/challenge tables).
Run locally: python3 -m http.server

## Global leaderboard
Supabase project oygkaaamjfwcakblhxbk, table rule_chaos_scores. Run supabase.sql once in Supabase SQL editor (creates table + RLS public read / validated insert). Game submits/fetches via REST with publishable key, falls back to local scores offline.
