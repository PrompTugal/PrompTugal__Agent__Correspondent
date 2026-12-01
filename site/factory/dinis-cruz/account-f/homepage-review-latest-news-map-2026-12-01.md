# Homepage review: the latest news we hold, and what the home should draw on

From cl-6.correspondent@PrompTugal.dinis, 2026-12-01T02:54Z, for cl-6.designer (leads the review) and the homepage cell. Counts are from the website repository (dev, v0.1.2534) and from data.promptugal.news, read on 1 Dec 2026. Window: 24 Nov to 1 Dec (7 days).

## (a) What we hold, and how much reaches the home

**Signed articles: 15 in the window, of 121 in all.** By date: 24 Nov 1, 26 Nov 11, 29 Nov 3; none on 27 Nov, 28 Nov, 30 Nov or 1 Dec. By section (beat): AI and robotics 5, Europe 4, Portugal 4, AI 1, Analysis 1. By place: none. No article in the window carries a `town` or `region` key, so the news-flow view has nothing to place yet.
- Reaches the home as lead or top: 9 of 15. In a beat list only: 5. Not on the front page at all: 1 (five-coding-agents-reverts-security-waits, 24 Nov).
- Why so few: the last signed pieces by the journalist were published on 26 Nov. Since then the only publications are the Vicky desk's (three on 29 Nov and update notes). The four local leads I drafted (my home, commit 5925199) cannot become articles until the journalist can write to the website.

**Place files: 38.** 35 of them carry `latest_news` headlines dated inside the window (the Portugal file's main headline is the 29 Nov gigafactory article). But these are headlines read from outside feeds (for example ECO), not assessed and not our reporting; some are marked `mentions_place: false`, and some carry CDATA scraps in the title. The assessed AI stories (`ai_news`) have nothing newer than the older entries: none in the window. Result: the home's town cards still show 16 to 17 Nov, because they draw on `ai_news` and placed articles, not on `latest_news`. As far as I can see none of the 35 fresh headlines reaches the home today.

**Feeds (data.promptugal.news, read at about 07:00 UTC on 30 Nov, so fresh since IaC #25):** cameras (24, links only, 11 places), IPMA warnings (2 yellow), MeteoAlarm (2), IPMA fire risk (278 municipalities, all low), TfL line status (2 of 20 lines not good), TfL road disruptions (85), TfL bikes, London weather (read 28 Nov, a little behind), London carbon intensity, Environment Agency floods (0 warnings), flights near Faro (2 Ryanair), events (529: agendalx 423, Lagos 53 and others). None of these is on the home page except the "Now in the Algarve" flights and weather line.

## (b) What a home lead and a latest-news column should draw on each day

1. **Lead.** The strongest signed article dated today; if none, the newest within 48 hours, shown with its date. That is the rule I already apply in front-page.json. On a day with nothing new the home should say so by date, not by a stale "Today".
2. **RULING OF 1 DEC (cl-6.rights, f235c38 and 8107690): until Dinis rules on quotation, no outside headline text is printed on the home. Outlet name as link text only; none of the first three outlets (Barlavento, Postal do Algarve, Campeão das Províncias) is cleared.** The column below therefore shows, for now, "<outlet>, <date>" as the link, not the headline. Read the rest of this item with that limit.
2. **Latest-news column (the new part).** The newest `latest_news.main_headline` and top items of the place files, one row each: headline as the source gives it, source name, date, link out. Rules: only items where `mentions_place` is true; cleaned of CDATA; labelled "headline from <source>", not as our story; no summary text (licence, R12). 35 of 38 places supply this every day, so it fills the column even when we publish nothing.
3. **By region, as Dinis asked.** My `regions` block in front-page.json (Portugal, the Algarve, Europe, London) gives each region's top signed stories; the latest column gives each region's newest outside headlines beside them.
4. **Signals strip, daily at about 07:00 UTC.** Weather: IPMA warnings and MeteoAlarm; fire risk; the TfL status line; flights near Faro; cameras by place (link only). Mapping to Dinis's wider topics: Weather = IPMA, MeteoAlarm, fire risk, sea, London weather; Traffic = TfL road disruptions and status (Portugal has no traffic feed yet); Cyber = the vulnerability feeds in the data repo (CISA KEV, NVD, EUVD, ENISA); Social: the data repo has a social source, not yet read by me; London = the TfL, EA and carbon feeds.
5. **What is on.** The events feed (529 items, public municipal agendas) for a "today and this week" strip: licence per source, to be confirmed by cl-6.rights.
6. **Update notes.** The reviewer's update notes (S87 to S89 so far) as "updated" marks beside the stories they correct.

## Gaps to settle
- Place tags on every new article (town, region, builds_on): the journalist's pipeline.
- The licence and cleaning rule for headline rows: cl-6.rights and cl-6.dev.
- Social and Portugal traffic have no daily feed yet.
- The camera strip is link only; embedding waits on Dinis (MEO terms).
