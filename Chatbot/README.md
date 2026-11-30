# Rule-Based Interactive Terminal Assistant / Chatbot

A rule-based customer support chatbot that runs in the terminal, built with Python 3
as part of my Datheon internship training (Task 4).

## Features
- Keyword and regular-expression (regex) matching to identify what the user is asking
- Multi-intent recognition: one message can get several answers
  (e.g. "What are your hours and prices?")
- Answers questions about business hours, products, prices, shipping, returns and contact details
- Input normalization: lowercase, whitespace and punctuation cleanup
- Conversation state management: greeting -> assisting -> exit
- Fallback replies when a question isn't understood
- Clean exit with `bye`, `exit` or `quit`
- Error handling for missing or invalid JSON files and empty input

## Technologies Used
- Python 3
- `re` (regular expressions)
- `json`

## Project Structure
    ChatBot.py        # main chatbot program
    sample_faq.json   # FAQ dataset (intents, patterns and responses)

## How to Run
1. Install Python 3.
2. Keep `ChatBot.py` and `sample_faq.json` in the same folder.
3. Run: `python ChatBot.py`
4. Chat with the bot. Type `bye`, `exit` or `quit` to leave.

## Example
    You: hello
    Bot: Hello! How can I help you today?
    You: what are your hours and prices
    Bot: We are open Monday to Saturday, 9:00 AM to 8:00 PM...
    Bot: Prices start from Rs. 1,500 for accessories...
    You: bye
    Bot: Thanks for chatting. Goodbye!

## How It Works
The bot cleans the user's input, checks it against the regex patterns in the JSON
dataset, and prints the matching pre-written response. New topics can be added by
editing the JSON file, with no code changes.

## Author
Your Name, Datheon Internship, 2026
