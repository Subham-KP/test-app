# quiz-cli

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Project Overview

`quiz-cli` is a lightweight Node.js terminal application that lets users take multiple-choice quizzes directly from the command line. The app loads quiz data from a JSON file, allows the user to select a category and number of questions, presents questions one by one, tracks score and progress, shows explanations, and offers a replay option at the end.

This project is intended for learners who want a simple, interactive way to practice programming knowledge without needing a browser or external services.

## Features

- Interactive command-line quiz experience
- Category selection before starting a quiz
- Adjustable number of questions per session
- Multiple-choice answer selection with input validation
- Colorized terminal output for clearer feedback
- Score tracking and progress display
- Per-question explanations
- Final results summary
- Review of incorrect answers after completion
- Replay support to start another round without restarting the program

## Tech Stack

- **Runtime:** Node.js `>=18.0.0`
- **Language:** JavaScript
- **Module system:** ES Modules
- **Built-in Node.js modules:**
  - `fs/promises`
  - `path`
  - `url`
  - `readline`

No external runtime dependencies were identified in the provided repository content.

## Project Structure

> The repository content appears to be nested, with the actual application located inside the inner `test-app/` directory.

```text
test-app/
└── test-app/
    ├── data/
    │   └── questions.json
    ├── index.js
    ├── package.json
    └── src/
        ├── colors.js
        ├── input.js
        └── quiz.js
```

### Important files and folders

- **`test-app/package.json`** - Project metadata, scripts, Node.js version requirement, and license declaration
- **`test-app/index.js`** - Main CLI entry point and application flow controller
- **`test-app/src/quiz.js`** - Core quiz logic, scoring, progress, and result review
- **`test-app/src/input.js`** - Terminal input handling and menu selection helpers
- **`test-app/src/colors.js`** - ANSI color/formatting helpers for terminal output
- **`test-app/data/questions.json`** - Quiz categories and question bank

## Setup Instructions

### Prerequisites

Make sure you have the following installed:

- **Git**
- **Node.js** `18.0.0` or later
- **npm** (typically included with Node.js)

### Installation

Clone the repository and move into the application directory:

```bash
git clone https://github.com/Subham-KP/test-app.git
cd test-app/test-app
```

Install dependencies:

```bash
npm install
```

> No external dependencies were identified in `package.json`, so installation should be minimal. This step is still recommended to ensure the npm environment is initialized correctly.

## Configuration

No runtime configuration files or environment variables were identified in the provided repository content.

## Running the Application

Start the quiz CLI with:

```bash
npm start
```

Equivalent command:

```bash
node index.js
```

## Usage Examples

After starting the app, the general flow is:

1. A welcome banner is shown in the terminal
2. Choose a quiz category
3. Choose how many questions to answer
4. Answer each question by selecting a numbered option
5. View your final score and feedback
6. Review missed questions
7. Choose whether to play again or exit

### Available quiz categories

The bundled question bank currently includes:

- JavaScript
- Node.js
- General

Each category contains **5 questions** in the provided `questions.json`.

### Example session

```text
$ npm start

Welcome to the quiz!

Select a category:
1. JavaScript
2. Node.js
3. General

Enter your choice: 1

How many questions would you like to answer?
Enter your choice: 3

Question 1 of 3
[Question text appears here]

1. Option A
2. Option B
3. Option C
4. Option D

Enter your choice: 2
```

> The exact wording and formatting may vary, but the interaction is menu-driven and uses numbered selections.

## Testing

Run the test script with:

```bash
npm test
```

Equivalent command:

```bash
node --test
```

### Notes

- A `test` script is defined in `package.json`
- No test files were identified in the provided repository content

If tests are expected, this area should be verified or expanded by the project owner.

## Build Instructions

No dedicated build step was identified in the provided repository content.

Because this is a Node.js CLI application using plain JavaScript, it appears to run directly without a separate compilation or bundling step.

## Deployment

No deployment configuration was identified in the provided repository content.

Specifically, no evidence was found for:

- Dockerfile
- `docker-compose.yml`
- CI/CD workflows
- Cloud deployment configuration
- Release scripts

This project appears intended for local command-line use.

## Extending the Question Bank

Quiz content is stored in:

```text
test-app/data/questions.json
```

Based on the provided repository content, the JSON structure contains:

- `categories`
  - category key (such as `javascript`, `nodejs`, `general`)
    - `name`
    - `questions`

Each question includes:

- `question`
- `options`
- `answer` (index of the correct answer)
- `explanation`

This makes the quiz content relatively easy to expand by adding new categories or questions in the same format.

## Contributing

Contributions are welcome. A typical workflow is:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run the application and tests
5. Submit a pull request

Because no formal contributing guide was identified, contributors should verify project expectations with the repository owner if needed.

## License

This project is marked as **MIT** in `package.json`.

No standalone `LICENSE` file was identified in the provided repository content.