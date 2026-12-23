# PokemonBattle

A live browser game where players catch, train and battle in real time. I'm Elior, a software practical engineer from Israel, and I build and run it on my own.

**Play it:** [pokemonbattle.online](https://pokemonbattle.online) (Hebrew and English, no sign-up needed to start)

The code is in a private repository, so this page shows what is inside.

## The game

- 900+ players have joined so far
- All 1,025 Pokémon, turn-based battles, live player-vs-player, trading, a player market, chat and a forum
- Runs in the browser on a computer or a phone

## How it is built

| Part | What I use |
| --- | --- |
| Backend | Python, FastAPI, WebSockets for battles and chat |
| Database | SQLite, 100+ tables |
| Frontend | JavaScript, HTML and CSS, without a framework |
| Server | Ubuntu on DigitalOcean, Caddy, Cloudflare |
| Testing | 600+ unit tests, a 1,300-check smoke suite, GitHub Actions |

```mermaid
flowchart TD
    P[Player's browser] <--> A[FastAPI server]
    W[Watchdog] -->|checks| A
    W -->|alerts| M[My phone]
    A <--> D[(SQLite)]
    D -->|nightly| B[Encrypted backups]
```

## Problems I had to solve

**Battles crashed under load.** In a load test with 60 simulated players, 1,195 requests failed and 37 battles crashed, because SQLite allows only one writer at a time. Writing less on every turn and changing how transactions start brought both numbers down to zero.

**Sign-ups froze the whole server.** Password hashing is slow on purpose, and while it ran, every battle and chat message had to wait. Moving it to a separate thread helped cut sign-up time under load from 18.8 to 2.9 seconds.

**Players used auto-clickers.** The game now scores suspicious behaviour and flags those accounts, and a person makes the final decision.

## How I work

I use Claude Code as my coding assistant. I decide what to build, test changes in a separate copy of the game, and approve each release myself.

---

PokemonBattle is an unofficial fan project. Pokémon is a trademark of Nintendo, Game Freak and The Pokémon Company, and the project is not connected to them.
