# Quiz CLI

An interactive terminal quiz game for practicing JavaScript, Node.js, and general programming fundamentals. It is implemented with native Node.js ES modules and built-in APIs, with no third-party runtime dependencies.

## Project Overview

Quiz CLI loads multiple-choice questions from `data/questions.json`, prompts the player to choose a category and quiz length, and runs the selected quiz in the terminal. Questions are shuffled, answers are checked immediately, and explanations are shown after each response. At the end, the program reports a score and performance message and reviews incorrect answers. Players can repeat quizzes without restarting the process.

The application is organized into a small CLI entry point, reusable readline input helpers, quiz/game logic, ANSI terminal-color utilities, and a JSON question bank. It uses asynchronous input operations and Node.js ES modules.

### Features

- Three question categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Multiple-choice question flow with input validation.
- Choose all available questions or a supported shorter length (3 or 5, depending on category size).
- Shuffled question order, progress bar, immediate correctness feedback, and explanations.
- Final score, performance feedback, and review of incorrect answers.
- Optional replay loop and colorized terminal output using ANSI escape codes.

## Tech Stack & Dependencies

- **Language:** JavaScript (ECMAScript modules).
- **Runtime:** Node.js 18 or newer (`package.json` declares `node >=18.0.0`).
- **Built-in modules:** `node:fs/promises`, `node:url`, `node:path`, and `node:readline`.
- **Third-party dependencies:** None.
- **Data format:** JSON question bank.

## File Structure

```text
repository-root/
└── test-app/
    └── test-app/                 # Application/package root
        ├── README.md
        ├── package.json
        ├── index.js               # CLI startup, question loading, and main loop
        ├── data/
        │   └── questions.json     # Category and multiple-choice question data
        └── src/
            ├── colors.js          # ANSI styling helpers
            ├── input.js           # Readline prompt, selection, and confirmation helpers
            └── quiz.js            # Quiz state, question flow, scoring, and results
```

The repository contains no separate environment template, lockfile, build configuration, or test files. The package directory is nested at `test-app/test-app/` in the repository.

## Prerequisites

- Node.js **18.0.0 or newer**.
- npm (bundled with Node.js) for the package scripts.
- An interactive terminal that supports standard input/output. ANSI color display depends on terminal support.

## Setup Instructions

Clone the repository and enter the application directory:

```bash
git clone https://github.com/arubiosanz/test-app.git
cd test-app/test-app
```

There are no external packages to install. Run directly with Node.js or use the npm start script:

```bash
node index.js
# or
npm start
```

No environment variables or additional configuration are required. The question file is read relative to `index.js`, so the checked-in `data/questions.json` must remain in place.

## Usage Examples

Start the interactive game:

```bash
npm start
```

At the prompts:

1. Enter the number next to a category.
2. Choose `All questions`, `3 questions`, or `5 questions` when that option is available for the category.
3. Press Enter to begin, then enter the number corresponding to each answer.
4. Press Enter between questions, review the final results, and answer `y` to play again or `n` to exit.

The available categories contain five questions each. The current implementation chooses shorter quizzes by taking the first 3 or 5 questions from the category's list and then shuffles that selected set for play. Since all supplied categories have five questions, the displayed quiz-length choices are `All questions`, `3 questions`, and `5 questions`.

Example interaction (the selected option numbers and correctness depend on the shuffled quiz):

```text
Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

Your choice (enter number): 1

How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions
```

The application is an interactive CLI; it does not expose HTTP endpoints or a separate command-line argument interface.
