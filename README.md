# Trackmania Club Overview

A free website and Discord bot for your Trackmania club. It collects everyone's
times on the seasonal campaign and Weekly Shorts, and turns them into
standings, replays, rivalries and a Hall of Fame. It updates itself every
couple of hours and carries your club's own name.

**[Set it up for your club →](docs/SETUP.md)** No coding, and no
server to run.

![Home page: the season leader, this week's Weekly Shorts and a 3D car](docs/images/home.jpg)

<sub>Every player, time and map in these pictures is made up.</sub>

## What you get

### Standings and times
- **Season:** every member's time, medal and gap to the club best on all 25
  maps, plus the season standings.
- **Weekly Shorts:** the same for each week, with past weeks kept. While Nadeo
  hides the times, it still shows who's 1st, 2nd and 3rd in the club on each map
  where that can be told.
- **Map pages:** the club leaderboard, the world record and who has held 1st.

![Weekly Shorts standings](docs/images/weekly.jpg)

### Replays
- Everyone's best run on a map, raced side by side with the world record, from
  above or in 3D.
- Live standings and speed, a chart of where the time goes, and sector times.
- Share a link to an exact moment.

![A replay seen from above, with live standings](docs/images/replay.jpg)

### Rivalries and players
- **Rivalry pages:** any two members, map by map and week by week, and who's
  closing in.
- **Player pages:** weekly results, medals, rivals and next targets.
- **Who beats whom:** how often each member is faster than each other member.
- Pick your name at the top and your results are highlighted everywhere.

![A rivalry page between two players](docs/images/rivalry.jpg)

### Hall of Fame
- 30 achievements showing everyone who has earned each: 7 all-time Legends, and
  23 that start fresh each season.

![Hall of Fame](docs/images/fame.jpg)

### Discord bot (optional)
- Posts new weeks, final results, new club 1sts and changes in the live
  standings.
- A Trackmania fun fact every 48 hours.
- Your own news, when you add a file to [`changelog/`](changelog/README.md).

### Comments (optional)
- Comments and reactions on every map, for members who have your club code.

## Try it first

With [Node](https://nodejs.org) 20 or newer, this opens a demo with a made-up
club. No accounts needed:

```bash
npm run demo
```

Then go to http://localhost:8080.

## What you need

| | For | Cost |
| --- | --- | --- |
| GitHub account | The website and the updates | Free (public repo) |
| Trackmania dedicated server account | Reading your club's times | Free |
| Your club's ID | Telling it which club to show | |
| Discord webhook | Bot posts (optional) | Free |
| Cloudflare account | Comments (optional) | Free plan |

You use your own accounts throughout. Your logins go in your repo's encrypted
GitHub secrets, never in its files, and nothing is sent to the makers of this
project. [How it works and how it's secured](docs/HOW-IT-WORKS.md) covers the
details, including what's public.

## Make it yours

- **Name and club:** `config.json`
- **Colours:** the variables at the top of `site/style.css`
- **Fun facts:** `funfacts/facts.md`
- **Achievements:** `site/achievements.js`

It's plain HTML, CSS and JavaScript with no packages to install. Run the tests
with `npm run test:all` (Node 22). Issues and pull requests are welcome.

## Licence and credits

The code is under the [MIT licence](LICENSE). These parts have their own:

- **3D car:** ["trackmania 2020 carsport"](https://sketchfab.com/3d-models/trackmania-2020-carsport-c8b80bfc1ed1427eb37f3eba8d1ecfbf)
  by amogusstrikesback2, CC BY 4.0, compressed. Keep the credit in the page
  footer. [Details](site/models/README.md)
- **three.js** r170, MIT. [Licence](site/vendor/three/LICENSE)
- **Exo 2** font, SIL Open Font License. [Details](site/fonts/README.md)

Data comes from Nadeo's services and [trackmania.io](https://trackmania.io).
This is a fan project, not affiliated with or endorsed by Nadeo or Ubisoft.
