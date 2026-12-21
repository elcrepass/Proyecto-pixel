# Codixel (vendored)

- Upstream: https://github.com/mankidev/codixel
- Commit: 604a9dcbcc4e386bc48188b5f7f49099f5d04db7 (2026-11-02)
- License: MIT (see `LICENSE`)

Only the files the skill needs are copied: `SKILL.md` and `core/pixel.js`.
The upstream `images/` folder (~23 MB of README examples) is left out; see the
upstream README for them.

The skill loads `core/pixel.js` from its own folder, so in this project that is
`.claude/skills/codixel/core/pixel.js`. It needs only Node's built-in `fs` and
`zlib`; no npm install.

To update: re-copy `SKILL.md` and `core/pixel.js` from upstream and change the
commit above.
