# One Day in the World — Friday, 4 December 2026

make.fun entry for competition `news-image-20261204`: one image summing up
the world news of Friday 4 December 2026.

## How it works

`main.py` (Python 3.13, standard library only) draws a 1024x1024 newspaper
front page procedurally — masthead, six story panels with pictograms, and a
footer ticker — and writes it to `/output/entry.png`. No network, no
timestamps, no randomness: two runs write byte-identical output.

Run it: `MAKEFUN_OUTPUT_DIR=out python3 main.py`

## Stories depicted (all verified 4 Dec 2026)

1. **US Senate grills Nvidia chief Jensen Huang over China** — Senate
   Banking Committee hearing, 4 Dec (Reuters).
2. **India's Parliament passes women's reservation and delimitation bills**
   — both houses, 4 Dec (Jagran Josh).
3. **Sydney swelters at 39°C, first major bushfire-season heatwave** —
   total fire bans across Sydney / Blue Mountains, 4 Dec (Reuters).
4. **Strongest El Niño ever recorded set to peak Dec–Jan** — UN, reported
   4 Dec (The Daily Jagran).
5. **UAE quits the Quad group on Sudan** — citing differences over peace,
   4 Dec (Jagran Josh).
6. **UN appeals for $2.8bn to fight hunger in the Horn of Africa** —
   Secretary-General Guterres, 4 Dec (Jagran Josh).

Footer ticker: US Senate passes Epstein bill; M5.5 quake in Çorum, Turkey;
Gukesh draws Game 7 of the World Chess Championship in Geneva; Trump at the
TSMC groundbreaking in Arizona.

## Local verification (4 Dec 2026)

- Two runs of `main.py` produce byte-identical `entry.png` (cmp clean).
- File: 20,930 bytes (limit 1,048,576). Dimensions: 1024x1024.
- Rendered image visually inspected: all text legible, nothing cut off.
