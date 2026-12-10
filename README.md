# Super_Mario

## Game states
The game is driven by a state variable and a jump table (`StateTable` in `main.asm`).
- **TITLE:** Up/Down moves the highlight, Enter on START begins the game, Enter on EXIT or Esc leaves to DOS.
- **PLAYING:** runs the frame order of Section 5.13. P pauses, Esc returns to the title, Mario's death goes to DYING and touching the flag goes to WIN SEQUENCE.
- **PAUSED:** everything is frozen and "PAUSED" is drawn over the picture; P resumes, Esc returns to the title.
- **DYING:** death animation (about 1.5 s), then LIFE LOST if lives remain or GAME OVER if not.
- **LIFE LOST:** shows the lives left for about 2 s, resets the level and returns to PLAYING.
- **WIN SEQUENCE:** Mario slides down the pole and walks to the castle, then LEVEL COMPLETE.
- **LEVEL COMPLETE:** shows score, coins and the time bonus (time left x 50); Enter returns to the title (Enter on level 1 can also continue to level 2).
- **GAME OVER:** shows the final score; Enter returns to the title.
- **EXIT:** restores the vectors and the timer rate, returns to text mode and exits to DOS.

## Bonus features
- Sound effects on the PC speaker (jump, coin, brick, stomp, power-up, fireball, hurt, death, win, hurry warning); M = mute.
- Walking animation for Small, Super and Fire Mario.
- Second level (WORLD 1-2).
- Saved high score in MARIO.HI, shown on the title and Game Over screens.
- Fire flower with up to 2 bouncing fireballs (X key).
- Score pop-ups above the action.
- "Hurry": the TIME in the HUD blinks red below 100 with a warning beep.

## Known limitations
- The game was tested in DOSBox only, not on real hardware.
- Only one mushroom or fire flower can be active at a time.
- Only two levels exist and the world name on the HUD is fixed text.
