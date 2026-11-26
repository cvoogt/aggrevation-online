# Aggravation Online — Plan

An online version of our family's Aggravation rules on the 6-player hex board.
Hosted on GitHub Pages, sign-in with Google, live multiplayer across devices.

---

## 1. Board model (6-player hex board)

Six arms, one per color. Play order is **clockwise**. Colors (clockwise from bottom): blue, red, black, yellow, green, white.

Each arm has 14 track holes. In forward (clockwise) order:

| # | Hole | Notes |
|---|------|-------|
| 1–4 | out-column | runs outward from the center |
| 5 | end-row corner | |
| 6 | end-row | |
| 7 | **home entry** | uncolored middle hole; the last spot before this color's home |
| 8 | end-row | |
| 9 | **start hole** | colored corner hole; a **1** brings a marble out here |
| 10–13 | in-column | runs back toward the center |
| 14 | **horn** | shared corner hole between this arm and the next; a **6** brings this color's marble out here |

- **Main loop:** 6 × 14 = 84 holes, including the 6 horns.
- **Home:** 4 holes per color, running inward from that color's home-entry hole.
- **Base:** 4 off-board spots per color.
- **Center:** 1 hole (the pink one).

**Blue's route:**
1. Comes out on its start hole.
2. Goes up its in-column to its horn (the one shared with red), then around the board.
3. Comes back through white's horn, down blue's out-column, and across the end row.
4. Turns from the home-entry hole into home.

From the start hole to the home-entry hole is 82 steps.

Positions are stored as data (`{ kind: 'track'|'home'|'base'|'center', index }`) and drawn from computed hex coordinates. A 4-player board could be added later as another layout file.

---

## 2. Rules (house rules)

### Turn
- A player rolls **one die** per turn.
- If any legal move exists, the player **must** move. When there are several legal moves, the player picks one.
- A **6 always rolls again**, with no limit. *(Open: does a 6 with no legal move still roll again? Assumed yes.)*
- If there is no legal move, play passes to the next player.

### Getting out
- While you have no marbles out, only a 1 or a 6 can be used.
- **1:** bring a marble out onto your start hole, or move a marble 1 space.
- **6:** bring a marble out onto your horn, or move a marble 6 spaces.
- You cannot come out onto a hole your own marble is on.
- Coming out onto an opponent's or teammate's marble **kills** it, which sends it back to that player's base.

### Roll values
| Roll | Effect |
|------|--------|
| 1 | Move 1, **or** get a marble out (start hole), **or** move horn → center / center → any horn |
| 2 | Move 2, **or** swap one of your marbles on the board with any marble of another color (teammates included). Marbles in a home or base cannot be swapped. You must have a marble out to swap. |
| 3 | Move 3 |
| 4 | Move **backward** 4 |
| 5 | Move 5 with one marble, **or** split it between two of your marbles (e.g. 2+3). Each part can kill. |
| 6 | Move 6, **or** get a marble out onto your horn. Always roll again. |

### Movement
- **Your own marbles:** you can't land on or pass over them, on the track, the horns or in home.
- **Killing:** a marble is killed only by landing on it exactly, never by passing over it. Teammates can be killed.
- **Home:**
  - You can't pass your home-entry hole going forward, whether on the track or on the horns.
  - Entering home takes the exact count.
  - Marbles can move further up inside home but can't jump each other there.
- **Backward (4):**
  - You can back onto a horn.
  - You can back past your own home-entry hole. That leaves the marble just short of home, so it can go straight in on a later roll.
  - You can't move backward into home.

### Horns and center
- **On a horn:** a marble can hop horn to horn clockwise, with each pip being one hop.
- **No passing your last horn:** a marble can't hop past the horn just before its own arm, because that would pass its home.
- **Into the center:** a marble on a horn that rolls a **1** may move into the center.
- **Out of the center:** only a **1** gets a marble out. It can then go to **any** horn, and landing on a marble there kills it.

### Teams and winning
- **Setups:** any setup works, e.g. 6 players in 3 teams of 2, 6 players in 2 teams of 3, 4 or 2 players, or everyone for themselves.
- **Seating:** teammates are always staggered, never next to each other. Seating is assigned automatically to guarantee this.
- **Rolling for teammates:** once all of your marbles are home, you keep taking turns, rolling for a teammate. You must pick which teammate **before** rolling.
- **Winning:** a team wins when all of its marbles are home.

### Still-open questions
1. **Horns:** can a marble move onto the horns partway through a move? Can it leave them partway through a move? For example, could it hop 2 horns and then walk 3 track holes with a 5? Currently assumed: a marble moves either along the track or horn-to-horn for the whole roll, and horn hops only start from a marble already sitting on a horn.
2. **Leaving a horn:** after hopping horns, the marble continues along the track from whichever horn it stopped on. Assumed yes.
3. **Passing horns:** when a marble on the track simply passes over a horn, it is a normal track hole. Assumed yes.
4. **Wasted 6:** a 6 with no legal move still rolls again. Assumed yes.

---

## 3. Technical design

### Stack
- **Frontend:**
  - Vite + TypeScript, plain DOM or Preact, with the board drawn in SVG.
  - Published as a static site on **GitHub Pages**, deployed by a GitHub Actions workflow.
- **Sign-in:** **Firebase Authentication** with the Google provider. The `*.github.io` domain is added to Firebase's authorized domains.
- **Live state:** **Cloud Firestore.** All clients subscribe to the game document and update instantly. The free tier is plenty for family use.
- **Who can play:** an allowlist of family email addresses, enforced in Firestore security rules.

### Rules engine (`src/engine/`)
- Pure TypeScript with no UI or Firebase code.
- `legalMoves(state, roll) → Move[]` and `applyMove(state, move) → state`.
- Heavily unit-tested with Vitest: one test per house rule plus edge cases.
- The same engine runs in every client, and every client re-checks incoming moves.

### Data (Firestore)
```
games/{gameId}
  status: 'lobby' | 'playing' | 'finished'
  seats: [{ color, uid, name, team }]
  turn: { seat, roll | null, rolledFor: seat | null, rolledAt }
  marbles: { [color]: Position[4] }
  log: [...recent moves]
  version: number          // optimistic concurrency
users/{uid}  name, photo
```

### Cheating and consistency
- **The family-friendly version, first:**
  - Each move is a transaction.
  - The security rules allow writes only by the player whose turn it is.
  - The move must bump `version` by 1.
  - The dice are rolled in the browser. That's fine for family play.
- **Tamper-proof dice, later:** a Cloud Function rolls the dice and checks moves. This needs Firebase's paid plan (Blaze), though at family volume it will likely cost nothing.

### UI
- **Lobby:** create a game, share its link, pick seats/colors, set teams, start.
- **Game screen:**
  - the hex board
  - a dice button
  - legal-move highlights: tap a marble, then tap a destination
  - a split-5 flow and a swap-2 flow
  - a "roll for teammate" picker
  - a turn indicator and a move log
- **Works on phones.** Optional extras: sound, "your turn" notifications, rematch.

---

## 4. Build order

1. **Scaffold:** Vite, TypeScript, Vitest, and the GitHub Pages deploy workflow.
2. **Board data:** hole coordinates and track graph. The board is drawn in SVG to match the photo.
3. **Rules engine:** all the house rules, with a full test suite.
4. **Hot-seat play:** a local game on one device, to playtest the rules with the family.
5. **Firebase:** Google sign-in, Firestore games, security rules, family allowlist.
6. **Online play:** lobby, invite links, live sync, reconnecting.
7. **Polish:** animations, phone layout, notifications, and resuming games in progress.

### Your one-time setup (Firebase and GitHub)
1. Create a Firebase project and enable **Google** sign-in under Authentication.
2. Add `<your-username>.github.io` as an authorized domain.
3. Create a Firestore database in production mode.
4. Copy the web app config into the repo. It isn't a secret; access is controlled by the security rules.
5. In GitHub, set Pages to deploy from **GitHub Actions**.
