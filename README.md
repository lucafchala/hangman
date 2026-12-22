# hangman

Hangman for the terminal, in one Python file. A beginner project from 2021, kept as it was.

```bash
python3 "forca python.py"
```

One person types the word, the other guesses one letter at a time, with 5 lives.

**Known quirks:** the word stays visible on the screen after it is typed, upper and lower case count as different letters, and any answer to "Play again" starts a new game. A wrong letter answers "You alredy try this letter" even on the first try and takes no life, so the game can't be lost. To leave, press Ctrl+C.

If you use this in a video, please link the repository: <https://github.com/lucafchala/hangman>.
