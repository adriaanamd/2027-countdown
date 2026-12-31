# New Year Countdown

A lightweight, browser-based countdown timer for the next New Year.

## Features

- Live countdown to midnight on January 1
- Automatic calculation of the next New Year
- Responsive layout for desktop and mobile devices
- No dependencies or build step required

## Getting Started

1. Clone or download this repository.
2. Open `index.html` in a web browser.

To serve the project locally, run any simple static server from the project directory. For example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

To keep the countdown on screen instead of showing the birthday greeting during
the final two minutes, add `?skipBirthday` to the page URL, for example:
`http://localhost:8000/?skipBirthday`. You can also toggle this option in the
Test mode panel without changing the countdown time.

## How It Works

The page compares the current date and time with the start of the next January 1. It updates the countdown continuously and switches to the following year automatically when New Year arrives.

## Project Structure

```text
.
├── LICENSE
├── index.html
└── README.md
```

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for
the full license text.

