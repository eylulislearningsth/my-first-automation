# Daily viral news

Every morning a GitHub Action collects the stories that are blowing up worldwide and saves them here.

- **Top headlines** come from Google News Top Stories.
- **What the world is reading** comes from Wikipedia's most-viewed articles of the previous day, which is a good signal of what actually went viral.

Each day gets its own file in the [`news/`](news) folder, and the latest list is shown below.

<!-- NEWS:START -->
## Viral news for 2026-12-14

### Top headlines worldwide
_Could not load headlines today: HTTP Error 503: Service Unavailable_

### What the world was reading on Wikipedia yesterday
1. [Lee Majors](https://en.wikipedia.org/wiki/Lee_Majors) (735,726 views)
2. [Killing of JonBenét Ramsey](https://en.wikipedia.org/wiki/Killing_of_JonBenét_Ramsey) (305,916 views)
3. [UFC 335](https://en.wikipedia.org/wiki/UFC_335) (211,554 views)
4. [.xxx](https://en.wikipedia.org/wiki/.xxx) (155,161 views)
5. [Deen Castronovo](https://en.wikipedia.org/wiki/Deen_Castronovo) (150,053 views)
6. [Deaths in 2026](https://en.wikipedia.org/wiki/Deaths_in_2026) (149,864 views)
7. [Killing of Jacky Jie Cai Liang](https://en.wikipedia.org/wiki/Killing_of_Jacky_Jie_Cai_Liang) (137,892 views)
8. [Avengers: Doomsday](https://en.wikipedia.org/wiki/Avengers:_Doomsday) (134,678 views)
9. [Diego Lopes (fighter)](https://en.wikipedia.org/wiki/Diego_Lopes_(fighter)) (131,677 views)
10. [Dick Van Dyke](https://en.wikipedia.org/wiki/Dick_Van_Dyke) (130,299 views)

<!-- NEWS:END -->

## How it works

- `viral_news.py` fetches both sources and writes the Markdown.
- `.github/workflows/daily.yml` runs it every day at 06:00 UTC, whenever you push, and whenever you click **Run workflow** in the **Actions** tab.
- The workflow commits the results back to the repo, so run `git pull` before you change anything yourself.
