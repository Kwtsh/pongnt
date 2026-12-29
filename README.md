# Pongn't

A Pong-style paddle and ball game in a single HTML file. Play a friend, play the AI, or let two AIs play each other forever like a screensaver.

![The Pongn't menu](menu.gif)

[Download the game](https://github.com/Kwtsh/pongnt/releases/latest/download/pongnt.html)

## Play

Download `index.html` or the latest release `pongnt.html` and open it in a browser. There is nothing to install or build.

To host it with GitHub Pages, go to the repo's **Settings > Pages** and deploy from your main branch.

## Modes

- **Player vs player:** two people on one keyboard or touchscreen
- **Player vs AI:** you play the left paddle
- **AI vs AI:** plays match after match until you stop it
  
![Two Extreme AIs in a very fast rally](gameplay.gif)

## Controls

| Action | Control |
|---|---|
| Left paddle | W and S |
| Right paddle (player vs player) | Up and Down arrows |
| Your paddle (player vs AI) | Mouse, W and S, or Up and Down arrows |
| Touchscreen | Drag up and down; in player vs player, each on their own side |
| Pick a mode from the menu | 1, 2 or 3 |
| Pause | Space or P |
| Mute | M |
| Full screen | F |
| Back to the menu | Esc |

## Settings

- **Volume**
- **Points to win:** 1 to 99, 11 by default
- **Ball speeds up:** Classic (at 4 and 12 hits, then gradually) or Every hit
- **Colour:** White or Rainbow. With Every hit on, the rainbow speeds up with the ball.
- **AI skill:** Easy, Normal, Hard or Extreme, set separately for each side in AI vs AI, which also has Random

Settings are saved in your browser.

## How the AI works

The AI never misses on purpose. It always chases the ball, and loses the point only when it can't get there in time.

- **Easy** follows the ball's height with a slow paddle.
- **Normal** is a little faster and can tell where a straight shot will land.
- **Hard** also works out bounces, with some error, and aims steep shots away from the other paddle.
- **Extreme** is the fastest and reads every bounce exactly.

## Sound

The beeps are square waves generated in the browser with the Web Audio API: 459 Hz for the paddle, 226 Hz for the wall and 490 Hz for a point. There are no audio files.

## Notes

The menu font, [Silkscreen](https://fonts.google.com/specimen/Silkscreen), loads from Google Fonts. Offline, the game falls back to a monospace font.
