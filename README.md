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
- Phone support is new and has been tested on very few devices. Older or low-end phones may run it slowly or not at all.

More missions are planned.

## How to play

**Play in your browser: <https://fazmain.github.io/ekattor-the-game/>**

It works on desktop and laptop browsers (Chrome, Edge, Firefox, Safari) with a keyboard and mouse, and on phones with touch controls. On a phone, hold it sideways. The first load downloads about 8 to 25 MB depending on the device.

If it runs slowly, open Settings from the pause menu and lower the graphics quality.

### Running it offline

You can also download a build from the [Releases](../../releases) page. Unzip it, open a terminal in the folder and run `python3 -m http.server 8000` (on Windows, `py -m http.server 8000`), then open <http://localhost:8000>. Opening `index.html` by double-clicking will not work.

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

On a phone the controls are on screen: a thumb stick on the left, buttons on the right, and drag to look around.

## About the history

The raid, its date, its targets and the people named in the mission are real. The player character, Rafiq, is fictional, and the dialogue, the taking of the car, the checkpoint and the chase are dramatised. The game's closing card lists what was changed and the sources used. The city is a reconstruction of 1971 Dacca based on a 1952 Survey of Pakistan map and period photographs; it is an approximation, not a survey.

The car shown is a close relative of the Datsun 1000 used in the raid, because no accurate model of that car was available.

All voices in the game are synthetic. They are not recordings of, and are not meant to imitate, the real people portrayed.

## Credits and licence

The game uses 3D models, textures and sounds made by other people under Creative Commons licences. They are listed with their authors in [CREDITS.txt](CREDITS.txt), which is also shown in the game under *About & sources*.

This repository holds playable builds only. The game's code and original content are © their author, all rights reserved; third-party assets remain under their own licences.

## Feedback

Bug reports and comments are welcome through the [Issues](../../issues) tab. It helps to include your browser, your computer's graphics hardware, and the frame rate shown by F8.
