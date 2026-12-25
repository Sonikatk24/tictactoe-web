# Tic-Tac-Toe

> Two-player Tic-Tac-Toe.

## About

Two players take turns; the game detects wins and draws.

## Features

- Two players
- Detects wins and draws

## Tech stack

HTML, CSS, JavaScript. Tests use Python, unittest and Playwright.

## Project structure

```text
tictactoe-web/
├── index.html
├── style.css
├── script.js
├── tests/test_app.py
├── requirements.txt
└── results/
```

## How to run

Open `index.html` in a browser.

To run the test:

```bash
pip install -r requirements.txt
playwright install chromium
python -m unittest discover -s tests -v
```

## Results

**Program output**

![Program output - screenshot](results/output-screenshot.png)

<details>
<summary>Test output</summary>

```text
test_app (test_app.AppTest.test_app) ... ok

----------------------------------------------------------------------
Ran 1 test in 0.932s

OK
```

</details>

## License

MIT
