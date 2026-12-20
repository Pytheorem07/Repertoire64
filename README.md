# Repertoire64

**Free chess opening repertoire builder, trainer and AI coach** - runs entirely in your browser.

**Live app: https://pytheorem07.github.io/Repertoire64/**

## Features
- **Opening repertoire builder** - Create separate White and Black repertoires as a tree of moves with variations and comments. Import PGN files with variations and export everything as a backup.
- **Auto-build from real data** - Build a full-fledged repertoire in minutes from the Lichess masters database, Lichess players or ChessDB, with adjustable depth, style and size.
- **Live Stockfish analysis** - Stockfish runs in your browser and keeps analysing deeper like Lichess and Chess.com, with multiple lines, an evaluation bar and arrows, plus fast cloud evaluations.
- **Spaced-repetition trainer** - Drill your repertoire move by move. The move list starts empty and fills only as you play, so you really recall the lines.
- **AI chess coach** - Chat with an AI coach that sees your board and repertoire, plays and explains lines, edits your repertoire and runs tactics, calculation, plan and endgame practice. Bring your own free Gemini key.
- **Scout players and opponents** - Analyse any Chess.com or Lichess account: openings, results, time controls, weaknesses, habits and rating trends, then prepare against your next opponent.
- **Community repertoires** - Publish repertoires, browse by opening, like and review them, and follow Specialist authors approved by the admins.
- **Works offline and syncs** - Everything saves in your browser first. Sign in to sync repertoires, settings and chats across devices.

## Opening guides
[Italian Game](https://pytheorem07.github.io/Repertoire64/openings/italian-game.html), [Ruy Lopez](https://pytheorem07.github.io/Repertoire64/openings/ruy-lopez.html), [Scotch Game](https://pytheorem07.github.io/Repertoire64/openings/scotch-game.html), [Vienna Game](https://pytheorem07.github.io/Repertoire64/openings/vienna-game.html), [King's Gambit](https://pytheorem07.github.io/Repertoire64/openings/kings-gambit.html), [Queen's Gambit](https://pytheorem07.github.io/Repertoire64/openings/queens-gambit.html), [London System](https://pytheorem07.github.io/Repertoire64/openings/london-system.html), [English Opening](https://pytheorem07.github.io/Repertoire64/openings/english-opening.html), [Réti Opening](https://pytheorem07.github.io/Repertoire64/openings/reti-opening.html), [Catalan Opening](https://pytheorem07.github.io/Repertoire64/openings/catalan-opening.html), [Sicilian Najdorf](https://pytheorem07.github.io/Repertoire64/openings/sicilian-najdorf.html), [Sicilian Dragon](https://pytheorem07.github.io/Repertoire64/openings/sicilian-dragon.html), [French Defense](https://pytheorem07.github.io/Repertoire64/openings/french-defense.html), [Caro-Kann Defense](https://pytheorem07.github.io/Repertoire64/openings/caro-kann-defense.html), [Scandinavian Defense](https://pytheorem07.github.io/Repertoire64/openings/scandinavian-defense.html), [Pirc Defense](https://pytheorem07.github.io/Repertoire64/openings/pirc-defense.html), [Alekhine Defense](https://pytheorem07.github.io/Repertoire64/openings/alekhine-defense.html), [Slav Defense](https://pytheorem07.github.io/Repertoire64/openings/slav-defense.html), [Queen's Gambit Declined](https://pytheorem07.github.io/Repertoire64/openings/queens-gambit-declined.html), [King's Indian Defense](https://pytheorem07.github.io/Repertoire64/openings/kings-indian-defense.html), [Nimzo-Indian Defense](https://pytheorem07.github.io/Repertoire64/openings/nimzo-indian-defense.html), [Grunfeld Defense](https://pytheorem07.github.io/Repertoire64/openings/grunfeld-defense.html), [Dutch Defense](https://pytheorem07.github.io/Repertoire64/openings/dutch-defense.html), [Petrov's Defense](https://pytheorem07.github.io/Repertoire64/openings/petrov-defense.html), [Modern Benoni](https://pytheorem07.github.io/Repertoire64/openings/modern-benoni.html).

## Run it / deploy it
This is a static site: `index.html` plus a few files. Serve the folder with GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root).
Accounts, sync and the community use Firebase (see `firestore.rules` and the Admin > Setup tab inside the app).

Topics: `chess`, `chess-openings`, `opening-repertoire`, `chess-trainer`, `stockfish`, `lichess`, `ai-chess-coach`, `spaced-repetition`, `chess-analysis`.

Built by [Pytheorem07](https://github.com/Pytheorem07).
