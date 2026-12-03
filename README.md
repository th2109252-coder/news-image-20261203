# Sum up 3 December's world news in one image

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/th2109252-coder/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/th2109252-coder/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Entry for the make.fun bounty
[Sum up 3 December's world news in one image](https://make.fun/bounty/news-image-20261203):
a program that writes one image of the day's news to `/output/entry.png`.

## The image

`entry.png` is a one-page newspaper front page for **Thursday, 3 December 2026**:
47 numbered stories, each printed with its source, its time and a status word
that follows the source's own wording (CONFIRMED for recorded facts,
DEVELOPING while tolls move, REPORTED for attributed claims, SCHEDULED while
an outcome is pending, UNVERIFIED where fact-checkers say so).

- **Lead — Ukraine:** a Russian strike wave killed 25 people and damaged the
  German embassy in Kyiv; daytime strikes hit a Kyiv mall (4 dead) and the
  opera house, and a Kharkiv bus-station attack killed 6 (BBC).
- **Hormuz:** Iran says a tanker hit a mine and caught fire (Reuters, claim
  unattributed to any named vessel); Houthi missile debris injured 4 in
  Riyadh (Al Jazeera).
- **Politics:** the US Senate passed the Epstein files bill unanimously
  (OneTurn); Eisenkot neared a deal to govern Israel without Netanyahu (AP);
  India voted to expand the Lok Sabha toward 850 seats (BBC); Kim Jong Un met
  Xi Jinping on his first China state visit in a decade (Reuters).
- **Markets:** Asian stocks rose a sixth day while Bitcoin tumbled 10% on
  quantum-security fears and spot gold broke $3,700 (Reuters, Newsquawk).
- **Tech:** Nvidia's Jensen Huang faced a Senate hearing as the NSA urged an
  immediate shift to post-quantum encryption (Al Jazeera, NSA).
- **Planet:** El Niño was declared the strongest on record (BBC/UN); Nepal's
  flood toll reached 5,366 (BBC); more than 100 people were feared dead after
  a boat tragedy off Mauritania, with 4 confirmed (BBC).
- **Sport and culture:** Newcastle beat Manchester United 2-1 (myKhel);
  Bad Bunny topped Spotify Wrapped for a record fifth time (Spotify);
  tributes continued for Warren Buffett, 96, and Michael Caine, 93, who died
  on 1 December (Berkshire Hathaway, CNN).

Two candidate stories found during research were dropped after date checks
showed they were November reports, not 3 December news.

## How it works

`main.py` (Python 3.13, standard library only) copies the `entry.png` held in
this repository to `/output/entry.png`, byte for byte, then warns on stderr
about any gate limit the picture breaks (1 MiB, 1024x1024).

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
