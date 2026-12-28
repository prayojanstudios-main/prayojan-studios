# Chess Trainer · Think before you move

[All products](../README.md) / [Open the web trainer](https://www.prayojanstudios.org/chess) (Google sign-in)

Try playing **e4** without dragging a pawn. Now picture the opponent's reply and your next move before entering either. Chess Trainer makes the act of visualising a line part of the exercise.

![Chess Trainer after e4, with a notation keyboard and Play, Calculate and Progress tabs](../assets/chess.png)

**Play** using notation. **Calculate** a short sequence. **Review** what actually happened and compare it with your prediction.

The engineering challenge was making rejection useful: a typo, an illegal move and a legal but weak move deserve different feedback. A review should describe what the game record supports, not present a guess as an observed mistake.

I built the learning interactions and review experience around existing chess software, including [chess.js](https://github.com/jhlywa/chess.js) and [Stockfish](https://stockfishchess.org/). I did not build the chess engine. The Android edition has been through internal testing; the browser experience is the public entry point.
