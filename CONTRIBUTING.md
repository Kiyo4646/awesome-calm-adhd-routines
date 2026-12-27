# Contributing a Calm Routine

PRs are welcome! Great routines in this repo share 3 traits:
1. **Short & concrete:** 3–5 tiny sequential steps (total 3–20 minutes).
2. **Low guilt:** Works on tired, distracted, or imperfect days.
3. **Portable JSON:** Add `routines/<slug>.json` using this schema:

```json
{
  "v": 1,
  "t": "Routine Name",
  "i": "sun",
  "d": "morning",
  "s": [
    { "t": "Step 1", "i": "droplets", "s": 60 }
  ]
}
```

Allowed `d` values: `morning`, `evening`, `custom`. Durations are in seconds (`5`–`7200`).
Allowed icon keys: `sun`, `moon`, `droplets`, `wind`, `sparkles`, `coffee`, `book`, `heart`, `leaf`, `flame`, `clock`, `music`, `bed`, `pen`, `footsteps`, `smile`, `smartphone`, `eye`, `check`, `compass`.
