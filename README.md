# Map of the unknown

By [Ozfer](https://github.com/Ozfer) &middot; [live chart](https://ozfer.github.io/map-of-the-unknown/)

An interactive sea chart of **191 open questions** across ten fields: Cosmos, Matter,
Earth, Life, Body, Mind, Machines, Society, Past and Numbers — plus **27 we have
answered**, which sit on the island itself.

The island in the middle is what we know. The farther a question lies from shore, the
further we are from an answer:

| Band | Meaning |
| --- | --- |
| The island | we worked these out |
| Shallows | we know how to find out |
| Shelf | good leads, missing evidence |
| Open sea | rival ideas, no decisive test |
| The deep | we may be asking it wrong |

Pick a field to chart it in full, tick the distances you want to see, search, or sail
somewhere at random. In the overview the chart shows only the 28 landmark questions,
so the island stays readable; choosing a field reveals that wedge's full set.

Red triangles mark the four Millennium Prize problems that had major AI-assisted
claims in 2026. None had been independently verified as of 23 December 2026.

## Getting around

- **The distance menu takes several at once.** Every band starts ticked. Untick
  *The island* to put the settled questions away and keep the four bands of water,
  or any other combination; *Show all distances* puts them back. An unticked band
  leaves the chart completely, neighbours and landmarks included.
- **The island holds the settled questions.** Continental drift, the double helix, the
  Higgs, Linear B, Fermat's last theorem and twenty-two others. They are what the
  island is made of, and they make the sea's edge mean something: it has moved.
- **See also.** Related questions are joined by a line across the chart and listed on
  the card. The sectors keep neighbours apart — consciousness, anaesthesia and animal
  minds are one question in three places — and the chords put them back together.
- **Sound the depth.** A guessing game: given a question, say how far from an answer it
  is, then see where the chart puts it and why.
- **Next and Previous shuffle.** They walk a random permutation of whatever currently
  matches, not the list order, so nothing comes up twice until the whole set has been
  seen. Previous still goes back to the question just read, and jumping in from the
  map, the index or a link starts a fresh round from there.
- **Every question has its own link.** Selecting one puts it in the address bar as
  `#q=dark-matter`, so a single question can be shared or bookmarked. All 191 slugs
  are unique.
- **Every question links to Wikipedia.** The 191 article titles were each checked
  against the Wikipedia API; the one question with no article of its own
  (cosmic magnetism) falls back to a search.
- **What moved recently** lists the 29 questions where something changed in the last
  two years, newest first. It is collapsed by default; open it from the heading. A
  dated question also shows its last movement on the card.
- **Propose a question** and **Report a bug** in the footer each open a pre-filled
  GitHub issue. The bug link works without scripting; with it, the report also carries
  the page link, which question was open, the screen size and the browser.

## Running it

It is one self-contained `index.html` with no build step and no dependencies beyond
a Google Fonts stylesheet. The only other files are `og.jpg`, the social preview card,
and this README. Open the file, or serve the folder:

```
python3 -m http.server
```

## A caveat

This is a starting chart, not a complete one — nobody can list everything we don't
know. The distances from shore are a judgment, not a measurement, and experts would
argue with some of them. Most entries are summaries written from general knowledge;
check a primary source before relying on anything here. A "last movement" date marks
the most recent development this chart knows of, which is not always the most recent
in the field.
