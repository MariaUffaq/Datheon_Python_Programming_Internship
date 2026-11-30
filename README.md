# Datheon Python Programming Internship

A collection of Python projects built during my Python Programming Internship at Datheon. Each project is a standalone console application that demonstrates core programming concepts and has its own README in its folder.

## Projects

| Project | Description | Main File |
|---|---|---|
| [Hangman](./HANGMAN) | Terminal-based word guessing game with ASCII gallows art, input validation, and a replay option | `hangman.py` |
| [Chatbot](./Chatbot) | FAQ-based console chatbot that answers questions using data from a JSON file | `ChatBot.py` |
| [File Organizer](./FileOrganizer) | Script that sorts files into folders and records its actions in a log file | `organizer.py` |

## 1. Hangman Word Guessing Game
An interactive game where the player guesses a hidden word letter by letter within 6 attempts.
- ASCII gallows art that updates with each wrong guess
- Tracks guessed letters and ignores duplicate guesses without penalty
- Random word selection from an English word list (`Words.txt`)
- Victory and defeat screens

## 2. Chatbot
A console chatbot that replies to user questions based on a set of FAQs stored in `sample_faq.json`.
- Loads questions and answers from a JSON file
- Matches user input to the best answer

## 3. File Organizer
A utility that automatically organizes files in a directory.
- Sorts files into folders
- Writes each action to `organizer.log`

## Skills Demonstrated
- Python fundamentals: functions, loops, conditionals, lists, sets, dictionaries
- String manipulation and input validation
- File handling (text, JSON, logging) and error handling
- Modular, readable code structure

## Requirements
- Python 3.x
- Standard library only

## How to Run
Open the project folder in a terminal and run its main file, for example:

    cd HANGMAN
    python hangman.py

## Author
**Maria Uffaq**
Python Programming Intern, Datheon
