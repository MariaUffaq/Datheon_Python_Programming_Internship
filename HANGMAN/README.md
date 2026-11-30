# Hangman Word Guessing Game (Console)

A modular, terminal-based Hangman game written in Python 3. The player guesses a hidden word one letter at a time, with ASCII gallows art that updates after every incorrect guess.

## Features
- Random word selection from a 10,000-word English list (with a built-in fallback list)
- ASCII gallows art with 7 stages (0 to 6 mistakes)
- Masked word display (e.g. `_ y _ h o _`)
- Tracks previously guessed letters
- Input validation: single letters only
- Duplicate guesses are rejected with no penalty
- Victory and defeat screens, plus a replay option

## Concepts Demonstrated
String manipulation, sets and lists, functions and modular design, control flow (`while`, `if/elif/else`), file handling, and error handling (`try/except`).

## Requirements
- Python 3.x
- Standard library only (`random`)

## How to Run
1. Save the word list as `words.txt` in the same folder as
