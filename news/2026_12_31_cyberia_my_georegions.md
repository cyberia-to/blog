---
tags: news, cyberia, cyberia-my, cyberstates
date: 2026-12-31
---
# the states of cyberia.my stand in the four georegions

cyberia-my #48 moved the roll of states on cyberia.my from the old ten regions to the four georegions: Americas, Eurasia, Africa and Atlantis. the owner's note of 2026-12-31 divides Earth this way, and cyberia.my carries a copy of the cyberstates roll in `src/earth_states.json`. the pull request landed after cyberstates#4.

`scripts/sync-earth-states.py` now names the four georegion listings it leaves out; with the old names it would have let Atlantis in as a state. the script re-made `src/earth_states.json` from cyberstates#4: 232 states, Eurasia 86, Atlantis 73, Africa 50, Americas 23. Bir Tawil joins the list, now a part of Africa, and the capital and token prices move too, because the copy was older than the last refresh of cyberstates. a follow-up commit placed Hong Kong in Eurasia in the synced states.

## sources

- https://github.com/cyberia-to/cyberia-my/pull/48
- https://github.com/cyberia-to/cyberia-my/commit/766f6a16e57d85244b79e04c4ab5577f3616c397
- https://github.com/cyberia-to/cyberia-my/commit/8344085be40019a4d13f84fd0a5b1a7207f640cd
