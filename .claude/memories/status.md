# Status

- Moved from Laravel 6 / Passport 9 / Mix 5 / Vue 2 to **Laravel 13, Passport 13 and Vite** on 2026-11-27 (PR #9), which
  cleared 228 alerts.
- Passport 13 is configured in `AppServiceProvider::register` to behave like Passport 9: integer client ids
  (`Passport::$clientUuids = false`, so old clients and tokens stay valid), password grant on, the
  `/oauth/clients|scopes|personal-access-tokens|tokens` JSON API kept for the Vue components, device code grant off.
  Passport 13 ships no views, so the app has its own.
- **Rule:** don't switch to UUID clients or drop the JSON API without checking the front end.
- 0 open alerts on 2026-11-28. Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
