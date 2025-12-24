# Tenzies Game

A fun, fast-paced dice game built with React and Vite. Roll the dice until they all match, but strategize by holding onto the values you want to keep!

## 🎮 How to Play

1.  **Start the Game**: Click "Roll" to get your first set of 10 dice.
2.  **Hold Dice**: Click on any die to "freeze" it at its current value. Held dice will turn green.
3.  **Roll Again**: Click "Roll" to change all dice that are NOT held.
4.  **Win**: The game is won when all 10 dice are the same value and all are held.
5.  **Celebrate**: Enjoy the confetti when you win and click "New Game" to play again!

## ✨ Features

-   **Interactive UI**: Smooth clicking and rolling experience.
-   **State Management**: Uses React hooks (`useState`, `useEffect`) for game logic.
-   **Dynamic Styling**: Visual cues for held vs. unheld dice.
-   **Confetti Celebration**: Integrated `react-confetti` for a rewarding win state.
-   **Unique IDs**: Uses `nanoid` for stable key management.

## 🛠️ Tech Stack

-   **React 19**: Frontend library.
-   **Vite**: Next-generation frontend tooling.
-   **CSS3**: Custom styling for the dice and game board.
-   **Lucide React**: (Optional) For any icons.

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps:

### Prerequisites

-   Node.js (v18 or higher recommended)
-   npm

### Installation

1.  Clone the repo
    ```sh
    git clone https://github.com/yourusername/tenzies.git
    ```
2.  Navigate to the project directory
    ```sh
    cd Tenzies/my-app
    ```
3.  Install dependencies
    ```sh
    npm install
    ```
4.  Start the development server
    ```sh
    npm run dev
    ```

## 📝 License

Distributed under the MIT License.
