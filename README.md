# Tampa Bay Sideline

A mobile-first scoreboard for Tampa Bay Lightning, Rays, and Buccaneers fans. It shows only the Lightning's NHL games, the Rays' MLB games, and the Buccaneers' NFL games. The static site is designed for GitHub Pages. Schedules and scores come from ESPN's public, unofficial JSON API; game summaries provide expandable team comparisons and sport-specific player box scores. The selected time zone is saved in the browser's `localStorage` and defaults to Eastern Time.

## Run locally

Open `index.html` in a browser. The app is plain HTML, CSS, and JavaScript and needs no build step or local server.

## Deploy to GitHub Pages

The included workflow publishes the static app files on pushes to `main`. In GitHub, open **Settings > Pages** and select **GitHub Actions** as the deployment source.

## Data sources

- Team schedules: `site.api.espn.com/apis/site/v2/sports/{sport}/{league}/teams/{teamId}/schedule`
- Game summaries and box scores: `site.api.espn.com/apis/site/v2/sports/{sport}/{league}/summary?event={id}`

The configured ESPN teams are the Lightning (`hockey/nhl`, team ID `20`), Rays (`baseball/mlb`, team ID `30`), and Buccaneers (`football/nfl`, team ID `27`).

These endpoints are public but undocumented by ESPN and may change. The site has no server-side proxy; ESPN availability and browser cross-origin access are required.