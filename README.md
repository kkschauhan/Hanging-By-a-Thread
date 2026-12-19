# Hanging by a Thread

Guess the hidden word before you make five wrong guesses. Team Lexus built this game for Hack Reddit 2025 using Devvit. Each puzzle runs inside a Reddit post.

[See the game logic](src/main.tsx) · [Set up the project](#installation)

## Demo

![Hanging by a Thread game board with the letter keyboard](preview/preview_1.png)


[Open the Reddit post](https://www.reddit.com/r/lexusHangingbyaThread/comments/1jm1mjr/lexushangingbyathread_hello_world/)


---

## 📌 Table of Contents

- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Features

- **Reddit Integration** – Runs natively as a custom post type using Devvit.
- **Fully Responsive** – Automatically adjusts layout and font sizes for both desktop and mobile screens.
- **Animated Hangman** – Stick figure appears line by line for each incorrect guess.
- **QWERTY Keypad** – Clickable keyboard for guessing letters.
- **Game Over Conditions** – When the game is won or lost, the keypad is removed from the screen.
- **Easy Deployment** – Can be deployed to any subreddit in minutes.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/kkschauhan/Hanging-By-a-Thread.git
cd Hanging-By-a-Thread
```


### 2. Install Dependencies

```bash
npm ci
```

This project uses the **Devvit public API**. Make sure you have the **Devvit CLI** installed.  
Follow the [Devvit installation guide](https://docs.devvit.io/) if needed.

### 3. Preview the game

The [Devvit manifest](devvit.yaml) identifies the original app as `hangbythread`. If you fork the project, register your own app name and use a test subreddit you moderate. Follow the [Devvit documentation](https://docs.devvit.io/) for the playtest command supported by your CLI version.

## Usage

### Game Play
- The player is presented with a **hidden word** and a **keyboard**.
- Clicking a letter **reveals** its occurrences in the word or **counts as a wrong guess**, gradually drawing the Hangman figure.
- When the player **correctly guesses** the word, they **win**.
- The fifth wrong guess ends the game.

## Deployment

### Authenticate with Devvit

Log in to your **Devvit** account using your **Reddit credentials**:

```bash
devvit login
```
### Deploy to Your Subreddit

Check the app name in `devvit.yaml`, then follow the [Devvit deployment instructions](https://docs.devvit.io/) to upload the app and install it on your test subreddit.

### Verify Deployment

Visit your **subreddit** and create a new post with your **custom post type** to see your Hangman game live on Reddit!

## Contributing

Contributions are welcome! If you have ideas for improvements, please follow these steps:

1. **Fork** the repository.
2. **Create a new branch** (`git checkout -b feature/YourFeature`).
3. **Commit your changes** (`git commit -am 'Add new feature'`).
4. **Push to the branch** (`git push origin feature/YourFeature`).
5. **Create a new Pull Request**.

For major changes, please open an **issue** first to discuss what you would like to change.

## License

This project is licensed under the **MIT License**.

## Acknowledgments

- Thanks to the **Devvit Playground** team for their amazing platform and documentation.
- Special thanks to **Reddit** for supporting innovative community projects.
- Inspired by **classic Hangman games** and modern **web development techniques**.
- **Developed by us during Hack Reddit 2025.**
