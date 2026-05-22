# StoryWars

---

## Table of Contents
1. [Introduction](#introduction)
2. [Technologies Used](#technologies-used)
3. [High-Level Components](#high-level-components)
4. [Launch & Deployment](#launch--deployment)
5. [Illustrations](#illustrations)
6. [Roadmap](#roadmap)
7. [Authors and Acknowledgment](#authors-and-acknowledgment)
8. [License](#license)

---

## Introduction

StoryWars is a 3-player online narrative game with 2 writers and a judge. Each writer is secretly assigned a genre and must steer a shared story towards it for the duration of the game whilst the opponent is pulling it in the opposite direction. The judge, who is in charge of determining the winner, interferes during the game by forcing quotes into writers' turns and using his ability to reduce a writer's time.  
### Goal
StoryWars relies on the basic idea of a game in which 2 opposing writers, who have been assigned different genres, attempt to one up one another: the writers thus engage in a narrative duel contributing to a single story in a round-based manner while trying to win the judge’s vote.

### Motivation
The core motivation of our game is to provide for a fun writing exercise that has the potential to engage its players through absurd and silly moments, whilst retaining a certain level of pressure provided by time constraints, which are only made worse by the presence of a judge capable of influencing the pace of the game by demanding the incorporation of specific quotes into any of the player’s writings.

### How It Works

* 3 players: 2 writers and 1 judge
* Genres: each writer is secretly assigned a genre
* Shared theme: the common story setting or hook that both writers must anchor their story to
* Turns: writers alternate adding to a single shared story, each trying to pull the narrative toward their designated genre
* Quotes: the judge can assign a random ZenQuotes quote to either writer at any time, the writer must then incorporate it within 2 of their own turns or face potential consequences
* Winning: whoever steered the story most convincingly toward their genre (in the judge's view) wins

---

## Technologies Used

* **Frontend Framework:** Next.js / React / TypeScript
* **UI Component Library:** Ant Design
* **Styling:** CSS Modules / Global CSS
* **State Management:** React Hooks (useState, useEffect, useRef)
* **Real-Time Updates:** Polling
* **Deployment:** Vercel

---

## High-Level Components

### Home Page [(link)](app/page.tsx)
The Home page is the first thing you see when launching StoryWars. From here you can register a new account, log in, browse past stories via the Stories button, or jump straight into the lobby. The page features a rotating tagline on the browser tab and a description of the game concept.

### Pre-Game Room [(link)](app/rooms/[roomId]/page.tsx)
The Pre-Game Room is the lobby where players gather before a game starts. Here you can select your role (Writer or Judge), chat with other players via the sidebar chat, and — if you are the lobby leader — configure the game settings such as round count and turn timer. The game starts once all roles are filled and the lobby leader presses Start.

### Game Page [(link)](app/games/[gameid]/page.tsx)
The Game Page is where the core gameplay happens. Two writers alternate turns contributing to a shared story, each trying to steer it toward their secret genre. The judge can assign quotes that writers must incorporate, reduce a writer's remaining time, and ultimately declare a winner during the Evaluation phase. The page polls the backend every second to keep all players in sync.

### Story Detail Page [(link)](app/results/[storyid]/page.tsx)
The Story Detail Page displays the full text of a completed story, allowing for players to revisit them. Each writer's genre is shown on the side panels alongside their username and community vote count. Users can vote for their favourite writer and see who won both by judge decision and by community vote.

### Profile Page [(link)](app/users/[id]/page.tsx)
The Profile Page shows a user's match history, win rate, bio and account information. Own profile holders can edit their bio, change their password or delete their account. The match history table correctly distinguishes between wins, losses and games played as judge.

## Launch & Deployment

### Run with npm
```bash
npm install
npm run dev
```

### Run with Docker locally
These methods work with the production backend

```bash
docker build -t sopra-client:local-test .
docker run -p 3000:3000 sopra-client:local-test
```

### Run with docker remotely
These methods work with the production backend
```bash
docker pull sopragroup14/sopra-fs26-group-14-client:intel
docker run -p 3000:3000 sopragroup14/sopra-fs26-group-14-client:intel
```
##### Frontend automatically deployed on pushing into the main branch.


---

## Illustrations
### Home Page
![Home Page](public/readme/homepage.jpg)
*The landing page where players can register, log in, or browse past stories.*

### Login Page
![Login Page](public/readme/loginpage.png)
*The login page where returning players can sign in to their account.*

### Profile Page
![Profile page](public/readme/profilepage.jpg)
*the profile page includes a variety of information about a user, including some game statistics*

### Pre-Game Room
![Pre-Game Room](public/readme/pregameroom.jpg)
*The lobby where players select their role, configure game settings and chat before the game starts.*

### Game Page
![Game Page](public/readme/gamepage.jpg)
*The core gameplay screen where writers alternate turns building the story while the judge observes.*

### Stories Page
![Stories Page](public/readme/storiespage.jpg)
*The archive of all completed stories, browsable by any logged-in user.*

### Story Page
![Story Page](public/readme/storypage.jpg)
*The full story viewer with genre panels, winner information and community voting.*

---
## Roadmap

### Feature 1: Multiple Judges
There is already some effort towards handling multiple judges. However, the game flow design behind it is not fleshed out which leaves this features as not done yet and in the need of correction and advancement.

### Feature 2: Interactive effect cards
The addition of a pool of cards which can be used by the writers and maybe even the judge. The effects could be for example that the opponent is forced to use three words with length being at least 16, or you can give yourself extra time, etc.

### Feature 3: Judge Quote
The judge can also incorporate quotes or use the option of fetching more/less fitting random quotes.

---

## Authors and Acknowledgment
* [@AntoGrgic49](https://github.com/AntoGrgic49)

* [@MaricBoris](https://github.com/MaricBoris)

* [@elvivbert](https://github.com/elvivbert)

* [@Monato11](https://github.com/Monato11)

* [@thomashonzi](https://github.com/thomashonzi)

---

## License
This project is licensed under the [GNU General Public License v3.0](LICENSE).

---