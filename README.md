# 2.Hangman_Game
Case Study – Basic Hangman with SQL (Completed)

Objective: Built a lightweight, console-based Hangman game in Python, powered by SQLite for word storage and basic score tracking.
Project Goal: Delivered a clean, playable version of classic Hangman where words are pulled randomly from a SQL database, and player wins/losses are logged—perfect for local play or teaching data basics.
Key Achievements:
Created a simple SQLite database (hangman.db) with a words table (id, word, category) and scores table (name, attempts, result).
Wrote core game logic: random word selection, letter guessing, 6-life limit, and win/loss detection.
Integrated SQL queries to fetch words and insert scores after each round.
Kept it terminal-only: no GUI, just pure Python + SQL—ideal for learning.

Focus: Hands-on SQL integration in a real script—because even games need data backends.

Steps Completed:
🗄️ Set Up SQLite Database and Tables
🔤 Populated Word List via SQL INSERT
🎮 Coded Hangman Logic with Random SQL SELECT
✅ Tracked Results with SQL INSERT on Game End
📊 Queried High Scores with SELECT and ORDER BY
