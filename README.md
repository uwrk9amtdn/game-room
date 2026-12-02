# Game Room

A small site for playing board games in the browser with other people, or against the computer. It comes with chess and its variants, Go, Gomoku and Mill, Tanks, Blade Toss, KickMyBalls, Penalty Shooters, and a word game, Word Race. One Node.js server runs everything: it keeps the list of players, the invitations and every match, and the browsers only draw what it sends them.

## What you can do

- **Play chess:** invite another player, or play a computer opponent that runs in your own browser (Stockfish for standard chess and Chess960, a simpler engine for the other variants, at 8 levels).
- **Variants:** Standard, Chess960, King of the Hill, Three-Check, Antichess, Atomic, Horde, Racing Kings, Crazyhouse and Double 16x16 (two armies each on a 16x16 board).
- **Time controls:** from 1+0 bullet to 30+20 classical, or a custom one.
- **Play Go:** on 9x9, 13x13 or 19x19, with 2 to 9 handicap stones if you like, against a person or a computer opponent that runs in your own browser (a Monte-Carlo tree search, at 8 levels). Area scoring with komi 7.5 (0.5 with handicap) and positional superko. After both players pass they mark the dead stones together, starting from the server's guess, and accept the count or resume play.
- **Go clocks:** Fischer (minutes plus an increment) or byo-yomi (main time, then periods).
- **Play Gomoku:** five in a row on 15x15 (or 19x19 for Freestyle), by Freestyle, Standard (exactly five) or Renju rules, where Black's forbidden moves are refused and marked on the board. The Swap2 opening can decide the colours. The computer opponent is an alpha-beta search at 8 levels, run in your browser.
- **Play Mill:** Nine Men's Morris, or its Six and Twelve Men's cousins (the last with diagonals). Pieces fly once a player is down to three. Threefold repetition, fifty moves each without a mill, and a board filled in Twelve Men's are draws, and draws can be offered. The computer opponent is an alpha-beta search at 8 levels, run in your browser.
- **Play Tanks:** a real-time duel in an arena of walls, the best of 1, 3 or 5 rounds. Drive with WASD or the arrows, aim with the mouse and fire with a click or Space; on a phone, touch the left half of the arena to drive and the right half to aim and fire. Shells ricochet off one wall, and three hits put a tank out. A round lasts two minutes at most, and the battle pauses while a player is away. The computer opponent, at 8 levels, finds its way round the walls, leads its shots, tries ricochets and dodges, and runs in your browser.
- **Play Word Race:** both players hunt for the same secret word at once, in English or Turkish, of 4 to 7 letters, the best of 1, 3 or 5 rounds. Every guess is coloured: green for a letter in its place, amber for one elsewhere in the word. You see the colours of your opponent's guesses as they come, but not the letters, until the round is over; the first to find the word takes it, and a player out of guesses (one more than the letters) can only watch. Hard mode makes every hint count in later guesses. With unlimited guesses nobody runs out, and only finding the word or the clock ends a round. Type on the keyboard or the one on screen (the Turkish Q layout for Turkish). After each round the word is shown with a link to its meaning. A round lasts four minutes at most. The computer opponent, at 8 levels, thinks faster and plays better the higher it goes, from heeding only some of the hints to choosing the guess that tells it the most, and runs in your browser.
- **Play Blade Toss:** a one-button sword duel, the best of 3, 5 or 7 rounds, in one of five arenas picked anew for each match. In some rounds the arena's ledges move, carrying whoever stands on them. The fighters run on their own. Armed, the button throws the sword at the angle it is swinging through, and nobody can jump with a sword in hand; a thrown sword drops as it flies, and glances off the side walls at the angle it came in, twice, still deadly, before it sticks. Empty-handed, the button jumps, and again in the air, kicks off a wall touched in the air, and held, clings to the wall and slides down it until let go. Swords stick in the floor, the ledges, the walls and the ceiling, and anyone can run over one to take it up, one at a time. Power-ups float in now and then, unless the invitation turns them off, for whoever runs or jumps into them first: a shield that turns one sword away, a triple blade, a steady hand that slows the swing, a laser throw that flies straight, a magnet that calls the nearest sword to an empty hand, a boomerang that comes back if it misses, a giant blade, and a spring pad that launches whoever runs over it. A hit takes the round; two at once are a double knock-out and count for nobody. Press Space, W, the up arrow or click, or tap the arena on a phone; a throw goes at the angle you saw when you pressed, even over a slow connection. The computer opponent, at 8 levels, times its throws against where you will be, banking them off walls too, jumps over yours and kicks off walls, and runs in your browser.
- **Play KickMyBalls:** one-on-one football with big heads, a match of 1:00, 1:30 or 2:00 of play; the clock stops for goals and pauses, and a match level at the end is a draw. Each player defends the goal on their side and always faces the other: run into the ball, head it, kick it (the boot swings up in front, and the higher the ball is struck the more it rises) or volley it in the air, and land on the crossbars or on your rival's head. A shot the keeper only got a touch to on its way in still counts for the shooter. After a goal the ball is dropped a little towards the side that let it in. Power-ups float over the pitch now and then, unless the invitation turns them off; knock the ball through one, or head it, to take it: a big head, a shrink for your rival, speed boots, a freeze that ices your rival, a fire shot that flies flat and hard and flattens anyone in its way, a beach ball much bigger than the ball, a wall across your own goal, and a moon jump. Run with A and D or the arrow keys, jump with W or the up arrow, kick with Space, S or the down arrow; on a phone, buttons under the pitch. Your own runs, jumps and kicks show at once, the browser stepping the same simulation as the server. The computer opponent, at 8 levels, follows where the ball is going, gets behind it, kicks, heads and volleys, falls back to guard its goal when you will reach the ball first, and hops over balls that get past it; it runs in your browser.
- **Play Penalty Shooters:** a reconstruction of Penalty Shooters 2 with its original stadium and player artwork. The single-player tournament offers ten fantasy leagues and a Turkey league of 32 clubs each, plus a Global Cup of 48 countries, or your own club replacing one entrant. Play three group matches, then advance through knockout rounds. The 48-team cup admits the top two in each group and the eight best third-place teams. In **My Team**, save a club name, one of thirteen shirt patterns, primary and secondary colours, and shorts colour in this browser. In 1v1, invite another player; both use their own saved clubs. Each match has five kicks per team, an early finish when the result is decided, and sudden death if tied. Hold the mouse or a touch to raise the shot target while it keeps moving sideways, then release to shoot. As goalkeeper, click or touch where you want to dive: the dive starts immediately on pressing. Turkey replaces the Mexico club league with clubs from the current TFF Süper Lig and 1. Lig tables; the roster sources and original asset rights are documented [here](games/penaltyshooters/client/assets/README.md).
- **During a game:** premoves (as many as you like, shown on the board), arrows and marked squares with the right mouse button, takebacks, draw offers, a chat with quick phrases, and stepping back through the moves (Go, Gomoku and Mill have takebacks, the chat and stepping back; Go also passing, Mill also draw offers).
- **Watching:** follow games in progress, or replay finished ones, from either side of the board.
- **Looks:** five site themes (Light, Dark, Sepia, Midnight, and Glass, frosted over a choice of six pictures); for chess seven boards and nine piece sets, for Go, Gomoku and Mill seven boards, four kinds of stones and coordinates on or off, chosen from the ☰ menu.
- **Feedback:** players send bugs and ideas from the ☰ menu, a message a minute at most, and the admin reads them in the panel.
- **Tape-Out (tester build):** a standalone single-player game embedded in the platform, protected by a tester password set in the admin panel. Everyone sees its card and who is playing; invitations are blocked during play. Saves stay in the browser. See [setup and hosting](doc/standalone-games.md).
- **Admin panel:** at `/admin`, behind a password, over HTTPS only and slowed against guessing: feedback, who is online, the games in progress, updates, statistics per day and per game, the server's health, and finished games to delete. See [DEPLOY.md](DEPLOY.md).
- **Phones:** the layout works on phones, and the site can be installed as an app. See [ANDROID.md](ANDROID.md) for building an Android APK.

## Running it

You need [Node.js](https://nodejs.org/) 22 or newer.

```sh
npm install
npm start
```

Then open <http://localhost:9494>. To play against someone else, they open the same address. On another device that means your computer's address on the network instead of `localhost`.

Two environment variables change the defaults:

| Variable | Default | What it does |
| --- | --- | --- |
| `PORT` | `9494` | The port the server listens on. |
| `DATA_DIR` | `data/` | Persistent runtime data, including finished matches and the Tape-Out tester password hash. |

Everything else lives only in memory: players, invitations and matches in progress are lost when the server restarts. A player who drops out mid-game has 30 seconds to come back before the game counts them as gone.

To keep it running on a FreeBSD or Linux server, without root, and have it update itself after every push, see [DEPLOY.md](DEPLOY.md).

## Tests

```sh
npm test
```

This runs the platform's tests in `test/` and each game's tests in `games/<id>/test/`, using Node's built-in test runner.

## How it is put together

```
server/      the Node.js server: static files, the WebSocket lobby, the archive
public/      the site around the games: page, styles, menu, connection
  js/kit/    a screen, setup dialog and stone board that games can share
             (Go, Gomoku and Mill use it)
games/       one folder per game, found by the server at start-up
  chess/
    server/  rules checks and the match itself (never sent to browsers)
    shared/  the chess engine, used by both the server and the browser
    client/  the game screen, board, bot, themes, pieces and sounds
  go/        laid out the same way: the rules, clocks and bot in shared/
  gomoku/    the same again
  mill/      and again, with a board of its own drawn in the kit's look
  tanks/     a real-time game: the server steps the battle 20 times a second,
             and the browser draws it on a canvas, moving its own tank ahead
  bladetoss/ real-time too: the duel is stepped by the same code on the server
             and in the browser (shared/sim.js), so the browser can show its
             own presses at once
  kickmyballs/ head football, built like Blade Toss: one simulation in
             shared/sim.js for the server, the browser's prediction and
             the bot, which has its own module in shared/bot.js
  penaltyshooters/ tournament and online penalty shootouts; the server owns
             turns and reaction deadlines, while the browser animates the
             original sprite artwork and plays the computer's actions
  wordrace/  the word lists in shared/words/, built by tools/build-words.js
             from open sources (tools/SOURCES.md)
test/        tests of the platform
```

Multiplayer games use the browser as a view. It opens a WebSocket to the server, sends what the player wants to do, and draws the snapshots the server sends back. The server is the only judge of what is legal. Tape-Out runs entirely in its embedded browser page; the platform manages its access and player status.

New games plug in without changing the platform. [games/README.md](games/README.md) explains the contract a game has to meet, with chess as the worked example.

## Licence

Game Room is free software under the [GNU Affero General Public License, version 3 or later](LICENSE). You may use, change and share it. If you run a changed version as a website for others, you have to offer them its source code too.

## Credits

The piece sets, sounds and variant icons come from [Lichess](https://lichess.org/), and the computer opponent is [Stockfish](https://stockfishchess.org/). Each comes with its own licence, kept next to the files:

- [pieces](games/chess/client/pieces/LICENSE.md)
- [icon font](games/chess/client/font/LICENSE.md)
- [sounds](public/sound/LICENSE.md)
- [backgrounds](public/backgrounds/LICENSE.md), from Wikimedia Commons
- [Stockfish](games/chess/client/stockfish/LICENSE.md)
- [Penalty Shooters 2 artwork, audio and team data](games/penaltyshooters/client/assets/README.md), by DParrot and the respective contributors; these assets have separate rights and are not covered by this repository's AGPL licence.
