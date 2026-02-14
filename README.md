# Java Slot Machine Game 🎰

A console-based **Slot Machine Game** built in Java.
This project simulates a basic slot machine where the player places bets, spins reels, and receives payouts based on symbol matches.

---

## Features

* Betting system with balance tracking
* Random symbol generation using `Random`
* Payout logic for:

    * 3 matching symbols
    * 2 matching symbols
* Replay system (play again option)
* Modular design using methods
* Console UI with formatted output

---

## Concepts Used

* Loops (`while`)
* Conditionals (`if`, `switch`)
* Arrays
* Methods
* Random number generation
* User input using `Scanner`
* Basic game logic and state management

---

## How the Game Works

1. Player starts with an initial balance.
2. Player places a bet.
3. The slot machine spins and displays 3 symbols.
4. The program checks:

    * If all symbols match → higher payout
    * If two symbols match → smaller payout
    * Otherwise → loss
5. Player chooses whether to play again.

---

## Example Symbols

🍋 🍌 🌽 🍗 🍛

Each symbol has a different payout multiplier.

---

## How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/your-repo-name.git
```

2. Open the project in IntelliJ IDEA or any Java IDE.

3. Compile and run:

```
javac _38_slotmachinegame.java
java _38_slotmachinegame
```

---

## Learning Outcomes

This project helped me understand:

* Structuring a larger console program
* Designing payout logic
* Managing program flow across multiple methods
* Testing and recalibrating logic repeatedly to ensure correct behavior

It was one of the most logic-heavy and mentally demanding projects I’ve built so far, but also one of the most interesting.
and also a tough part is to get the curly bracket in place
---

## Future Improvements

* GUI version using Java Swing or JavaFX
* Sound effects
* More symbols and bonus rounds
* Save player balance

---

## Author

ROHIT NIKAM
B.Tech CSE Student
Learning Java and building projects consistently.
