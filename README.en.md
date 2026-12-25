# Brawl Streak

[Português](README.md) · **English**

A website that keeps the history of Brawl Stars accounts and charts their progress.

**[Open the site](https://brawltracker.duckdns.org)** (the home page has an example profile, no login needed; for now, best on a computer)

> The name is provisional. This repository presents the project; the code is in a private repository.

![Account overview](imagens/en/visao-geral.png)

## The problem

The game's official API only shows the account as it is now and the last 25 battles. Brawl Streak collects the data little by little, stores every change and calculates the statistics from that history.

## What the site shows

- Trophies, rank and prestige over time
- Win rate by character and by mode
- The hours when the person plays most
- What is left to complete the account
- Unlocked skins, by rarity

The site has its own login and Google login, and works in Portuguese, English and Spanish.

| Battles | Progress |
|---|---|
| ![Battle statistics](imagens/en/batalhas.png) | ![Account progress](imagens/en/progresso.png) |

![Trophy history](imagens/en/historico-trofeus.png)

## How it works

```mermaid
flowchart LR
    A[Official game API] --> C[Collector]
    B[Community sources] --> C
    C --> D[(SQLite)]
    D --> E[Site API<br/>Node.js + Express]
    E --> F[Pages and charts<br/>JavaScript + Chart.js]
```

| Part | Technology |
|---|---|
| Server | Node.js and Express |
| Database | SQLite |
| Interface | JavaScript, HTML and CSS, no framework |
| Charts | Chart.js |
| Hosting | Linux on Azure, with Caddy and HTTPS |

## Highlights

- **Account ownership:** to prove an account is yours, you change the icon or name color inside the game, and the server checks it through the official API.
- **Security:** an audit before hosting found 12 risks, all fixed.
- **Performance:** in a simulation of a phone on a slow network, the first visit to the Overview page went from 3.54 s to about 2.8 s.
- **Tests:** 46 automated tests, with an empty database and a fake API.
- **Delivery:** one command releases a version, and the server returns to the previous one if the new one doesn't open.

## My role and the use of AI

Most of the code was written by AI agents, mainly Claude Code, under my direction. My part was to:

- define the product, the features and the order of the versions;
- compare options for visuals, login and hosting, and decide;
- test in real use, report errors and request an audit from a different AI tool;
- obtain BSInfo's permission to use their data.

The main lesson: generated code needs proof. Automated tests, measurements and real use.

## Credits and legal notice

Data from the official Brawl Stars API, [BSInfo](https://bsinfox.com) (authorized use) and RemoteAccess's BrawlAPI. Images from Supercell's Fan Kit and BSInfo.

This material is unofficial and is not endorsed by Supercell. For more information see Supercell's Fan Content Policy: www.supercell.com/fan-content-policy.

---

Luis Gustavo de Brito Lima · [LinkedIn](https://www.linkedin.com/in/luisgustavobl) · [GitHub](https://github.com/luisgustavobl)
