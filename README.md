# PrimeAsia Authors Atlas

**Open the atlas: https://atlas-science.github.io/PrimeAsia_atlas/**

A map of the people of **PrimeAsia, the IEEE Asia Pacific Conference on Postgraduate Research in Microelectronics and Electronics**: a meeting where students who prepare a
master's or a doctoral thesis show their first results in electronics.

- Every circle is a person who took part in PrimeAsia.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

Click a circle to see what the person did at PrimeAsia.
Type a name or a word of a title in the search box.

## Where it was held

PrimeAsia has organizers and a book of papers of its own.

| Host | Conference | Years in this atlas |
|---|---|---|
| none | held on its own | 2009, 2010, 2011, 2012, 2013, 2015, 2017 |
| APCCAS | [IEEE Asia Pacific Conference on Circuits and Systems](https://atlas-science.github.io/APCCAS_atlas/) | 2018, 2019, 2021, 2022, 2023 |

In 2024 PrimeAsia was one session of APCCAS; its papers of that year are in the APCCAS atlas.

## Where the data come from

- The papers: [Crossref](https://www.crossref.org/), where IEEE registers them (read 2026-12-23).
- The programme of 2012: the contents pages of the [printed proceedings](https://www.proceedings.com/17362.html).
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the sessions, chairs and keynotes of all years but 2012 and 2021.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
