# Wordle (C)

A command-line implementation of the popular **Wordle** game written in **C**. The game allows players to guess a hidden six-letter word in up to six attempts, providing color-coded feedback after each guess.

## Features

- Six-letter Wordle gameplay
- Easy and Hard game modes
- Color-coded feedback using ANSI escape codes
  - 🟩 Green: Correct letter in the correct position
  - 🟨 Yellow: Correct letter in the wrong position
  - ⬜ Default: Letter is not in the word
- Dictionary validation using `words.txt`
- Input validation for guesses and command-line arguments
- Hard mode enforces all previously discovered clues

## Requirements

- C compiler with C23 support
- A `words.txt` file containing valid six-letter words

## Compilation

```bash
gcc -std=c23 wordle.c -o wordle
```

## Running the Program

### Easy Mode

```bash
./wordle <secret_word>
```

Example:

```bash
./wordle planet
```

### Hard Mode

```bash
./wordle <secret_word> 1
```

Example:

```bash
./wordle planet 1
```

You can also explicitly start Easy Mode with:

```bash
./wordle planet 0
```

## How to Play

You have **6 guesses** to find the hidden six-letter word.

After each guess:

- Green letters are correct and in the correct position.
- Yellow letters are in the word but in the wrong position.
- Uncolored letters are not in the word.

In **Hard Mode**, every new guess must:
- Keep all previously discovered green letters in the same positions.
- Include all previously discovered yellow letters.
- Avoid letters confirmed not to be in the word.

## Error Handling

The program checks for:

- Incorrect number of command-line arguments
- Invalid game mode
- Secret word is not six letters long
- Secret word is not in the dictionary
- Invalid guesses
- Invalid Hard Mode guesses

## Project Structure

```
.
├── wordle.c
├── words.txt
└── README.md
```

## Concepts Used

- C programming
- Arrays
- Strings
- File I/O
- Command-line arguments
- Functions
- Loops
- Input validation
- ANSI terminal colors
