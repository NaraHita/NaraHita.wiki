# How to Play Wordle: A 2-minute Guide

**Wordle** is a popular online word game where you have six tries to guess a secret five-letter word. It's easy to learn but challenging to master. This guide will teach you the rules and provide tips to improve your strategy.

---

## Objective

Correctly guess the secret five-letter word within six attempts.

## How to Play

1. **Start Playing:** Visit the [official Wordle website](https://www.nytimes.com/games/wordle/index.html).
2. **Make a Guess:** Type any valid five-letter word using your keyboard and press `Enter` to submit it.

3. **Interpret the Tile Colors:**
   After you submit a word, the color of each letter's tile will change to give you clues.

   | Tile Color                                   | Meaning                                                             |
   | :------------------------------------------- | :------------------------------------------------------------------ |
   | <button class="correct"> A </button> `Green` | The letter is **correct** and in the **right position**.            |
   | <button class="found"> A </button> `Yellow`  | The letter is **in the secret word** but in the **wrong position**. |
   | <button class="wrong"> A </button> `Grey`    | The letter is **not** in the secret word at all.                    |
   | <button class="unused"> A </button> `Grey`   | **Unused** letter on Keyboard.                                      |

4. **Guess Again:** Use the clues from the colored tiles to inform your next guess. _Note: The game will remember the clues from your previous guesses and update the displayed game keyboard with the same color codes as above._

5. **Win or Lose:**
   - **Win:** You win by guessing the correct word. The game will show you statistics about your performance, if you are a registered user.
   - **Lose:** If you don't guess the word in six tries, the correct answer will be revealed.

---

## Tips for Success

- **Use Common Words:** Use a starting word that includes common vowels and consonants (e.g., `HEART` or `SPOIL` )
- **Process of Elimination:** Use a different set of alphabets, until you have narrowed down all the correct alphabets forming the final word. (e.g. Follow up with `DUCKY` or `BEGEM` or `FLOWN`)
- **Leverage Clues:** Avoid using `Grey` letters in subsequent guesses.
- **Check for Repeats:** Remember that letters can appear more than once in a word (e.g., "SPOON").

---

## Playing Your First Game

Let's walk through an example where the secret word is **"FETCH"**.

1. **First Guess: HEART**
   <paragraph align='center'>

   <box class="unused"> H </box><box class="unused"> E </box><box class="unused"> A </box><box class="unused"> R </box><box class="unused"> T </box>

   `E` is now in the correct position (Green).
   `H` and `T` are in the word but in the wrong position (Yellow).
   `A` and `R` are not in the word (Grey).

   <box class="found"> H </box><box class="correct"> E </box><box class="wrong"> A </box><box class="wrong"> R </box><box class="found"> T </box>
   </paragraph>

2. **Second Guess: SPOIL**  
   <paragraph align="center">

   <box class="unused"> S </box><box class="unused"> P </box><box class="unused"> O </box><box class="unused"> I </box><box class="unused"> L </box>

   `L` and `I` are in the word but in the wrong position (Yellow).
   `S` , `P` and `O` are not in the word (Grey).

   <box class="wrong"> S </box><v class="wrong"> P </v><box class="wrong"> O </box><box class="found"> I </box><box class="found"> L </box>
   </paragraph>

3. **Third Guess: BEGEM**
   <paragraph align="center">

   <box class="unused"> B </box><box class="unused"> E </box><box class="unused"> G </box><box class="unused"> E </box><box class="unused"> M </box>

   `G` is now in the correct position (Green).
   `B`, `E` and `M` are not in the word (Grey).

   <box class="wrong"> B </box><box class="wrong"> E </box><box class="correct"> G </box><box class="wrong"> E </box><box class="wrong"> M </box>
   </paragraph>

4. **Fourth Guess: LIGHT**
   <paragraph align="center">

   <box class="unused"> L </box><box class="unused"> I </box><box class="unused"> G </box><box class="unused"> H </box><box class="unused"> T </box>

   All letters are correct and in the right position (Green). **_You've won!_**

   <box class="correct"> L </box><box class="correct"> I </box><box class="correct"> G </box><box class="correct"> H </box><box class="correct"> T </box>
   </paragraph>

---

## FAQ

**Q: Can I play old Wordles?**
**A:** Yes, the New York Times maintains an archive of past puzzles called [Wordle Past Puzzles](https://www.nytimes.com/games/wordle/archive).

**Q: Is there only one puzzle per day?**
**A:** Yes. A new puzzle is released every day at midnight in your local time zone. Everyone around the world gets the same word.

**Q: What counts as a valid word?**
**A:** Wordle uses a common dictionary of five-letter words. Proper nouns, hyphenated words, or obscure slang are typically not accepted.

Now you're ready to play! Good luck and have fun.
