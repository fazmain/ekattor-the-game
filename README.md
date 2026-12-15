# Ekattor

**Beta, still in progress.** A third-person story game for the browser, set during the 1971 Bangladesh Liberation War.

The first mission, *Crack People*, follows the Crack Platoon's grenade raid on the Hotel InterContinental in Dacca on 9 June 1971: the briefing at Melaghar, a safehouse in New Eskaton, a borrowed car, an army checkpoint, the hotel on Minto Road, and the drive through the city afterwards. You play on foot and behind the wheel. Voices are in Bengali with English subtitles.

![The briefing at Melaghar](screenshots/briefing.png)
![DIT Avenue at dusk](screenshots/dit-avenue.png)

## Status

This is an early build of one mission, shared for testing. Expect rough edges:

- Character faces and some animations are unfinished.
- A few cutscene shots are still being reworked.
- Difficulty, especially the final chase, has not been tuned with many players.
- Performance has only been tested on a small number of machines.
- Desktop only. It needs a keyboard and mouse; phones and tablets are not supported yet.

More missions are planned.

## How to play

You need a desktop or laptop with a recent version of Chrome, Edge or Firefox, and Python 3 (already installed on macOS and most Linux systems).

1. Go to the [Releases](../../releases) page and download the latest `ekattor-…-play.zip`.
2. Unzip it.
3. Open a terminal in the unzipped folder and run:
   ```
   python3 -m http.server 8000
   ```
   On Windows, use `py -m http.server 8000`.
4. Open <http://localhost:8000> in your browser.

Opening `index.html` by double-clicking will not work. The game has to be served by a local web server, which is what step 3 does. Any other static file server works too, for example `npx serve`.

To stop the server, press Ctrl+C in the terminal.

## Controls

| Action | Key |
|---|---|
| Move | W A S D |
| Run | Shift |
| Crouch | C |
| Interact | E |
| Get in or out of a car | F |
| Drive | W throttle, S brake and reverse, A D steer |
| Handbrake | Space |
| Aim and throw a grenade | Hold G or the left mouse button, release to throw. Hold longer to throw further. |
| Look around | Mouse |
| Skip a line or cutscene | Enter |
| Pause | Esc |
| Show frame rate | F8 |

If the game runs slowly, open Settings from the pause menu and set graphics quality to Low.

## About the history

The raid, its date, its targets and the people named in the mission are real. The player character, Rafiq, is fictional, and the dialogue, the taking of the car, the checkpoint and the chase are dramatised. The game's closing card lists what was changed and the sources used. The city is a reconstruction of 1971 Dacca based on a 1952 Survey of Pakistan map and period photographs; it is an approximation, not a survey.

The car shown is a close relative of the Datsun 1000 used in the raid, because no accurate model of that car was available.

All voices in the game are synthetic. They are not recordings of, and are not meant to imitate, the real people portrayed.

## Credits and licence

The game uses 3D models, textures and sounds made by other people under Creative Commons licences. They are listed with their authors in [CREDITS.txt](CREDITS.txt), which is also shown in the game under *About & sources*.

This repository holds playable builds only. The game's code and original content are © their author, all rights reserved; third-party assets remain under their own licences.

## Feedback

Bug reports and comments are welcome through the [Issues](../../issues) tab. It helps to include your browser, your computer's graphics hardware, and the frame rate shown by F8.
