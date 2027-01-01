---
tags: news, cyberia, cyberia-my, soft3, hemera
date: 2026-12-31
---
# a returning browser of cyberia.my moves to the addresses of hemera 0.4

cyberia-my #49 made a returning browser move to the addresses of hemera 0.4. hemera and mudra moved to 0.4 on 2026-12-23, and from then the same seed derives another key and address and every word takes another particle; `main` had been red since. without a move, a returning visitor would have found their own signals failing VERIFY, their links pointing at particles no word holds, and a signed offer called changed. the owner chose the migration to the new addresses on 2026-12-31.

the move lives in `src/rehash.rs` and runs before the first page reads the store. words take their new particles, links follow, and signals whose old signature stands are signed again; a signed offer keeps its signature.

a review of #49 found that a signals record that did not parse was read as an empty one and written over. the move now stops at any record it cannot read and copies the words and signals aside before its first write. documents and the deal's record became modules of their own, so the wiring of a signed offer is tested.

## sources

- https://github.com/cyberia-to/cyberia-my/pull/49
- https://github.com/cyberia-to/cyberia-my/commit/b12eb0705b054b389c032cb4f0371c5b71c84d82
- https://github.com/cyberia-to/cyberia-my/commit/1cefee6b26085cec3fbf427ced69158a6e6be922
