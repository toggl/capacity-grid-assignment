# Worklog

Running notes on how this got built — decisions, assumptions, dead ends, and anything
left unfinished. Append as you go; a line or two per entry is right.

---

- CVE-2026-140097 lists Vite 8.2.5 as fixed, but npm returns 404 for it. Pinned 8.2.6, the first available patched 8.2 release, and locked Rolldown to its minimum compatible version (1.2.18).
