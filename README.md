# DCLunatics

A small group trip app for a weekend cruise: live squad chat, a shared day-by-day plan, and meetups others can join.

The page runs as a Claude artifact and relies on its runtime (`claude.use("db")` and `claude.use("user")`) for shared data and names. Opened anywhere else, for example on GitHub Pages, it loads but nothing saves or syncs.
