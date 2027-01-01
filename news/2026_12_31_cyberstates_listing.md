---
tags: news, cyberia, cyberstates
date: 2026-12-31
---
# the cyberstates listing fits one line and shows the whole map, and the table waits for a resting pointer

two cyberstates pull requests answered the owner's notes of 2026-12-31 on the interface. #5 made the listing chrome one line: the rating pills stay on one line at every width, tightening first and then scrolling, and the class switch and the color scale moved into the free middle of the top line, on `/` and `/tokens`. the class switch is now shown from 1100 px instead of 1360 px. the map is whole: the pane ends above the search dock, the svg fills it with no transform, and the frame holds every shore. Kerguelen, Saint Helena, Heard and Prince Edward had been outside the frame, so the land draws about a tenth smaller.

#6 fixed the way from a state on the map to its row in the table. every path crossed other states, and each of them scrolled the table to itself, so the neighbouring rows could not be reached. a pointer on the move now only lights the map, and the table goes to a state when the pointer has rested on it for 180 ms. the row found stays marked after the pointer leaves the map, until another row or state is chosen, and a row already in sight is marked and not scrolled.

## sources

- https://github.com/cyberia-to/cyberstates/pull/5
- https://github.com/cyberia-to/cyberstates/pull/6
- https://github.com/cyberia-to/cyberstates/commit/166a7558b96fa9cc74f447b894602d400c9f4353
