# Python-hand-Man-game
Is it code for playing hangman game on your phone
import os
import random

# Hangman drawings
HANGMAN_PICS = [
    """
   +---+
   |   |
       |
       |
       |
       |
=========""",
    """
   +---+
   |   |
   O   |
       |
       |
       |
=========""",
    """
   +---+
   |   |
   O   |
   |   |
       |
       |
=========""",
    """
   +---+
   |   |
   O   |
  /|   |
       |
       |
=========""",
    """
   +---+
   |   |
   O   |
  /|\\  |
       |
       |
=========""",
    """
   +---+
   |   |
   O   |
  /|\\  |
  /    |
       |
=========""",
    """
   +---+
   |   |
   O   |
  /|\\  |
  / \\  |
       |
=========""",
]

# Word database with hints
WORDS = {
    "MOBILE": "A portable smart device",
    "PYTHON": "Popular programming language",
    "GAMING": "Playing interactive video games",
    "ANDROID": "Popular open-source mobile OS",
    "SHADOW": "Dark shape formed by light block",
}


def clear_screen():
    # Clears mobile console output for cleaner view
    os.system("cls" if os.name == "nt" else "clear")


def start_game():
    word, hint = random.choice(list(WORDS.items()))
    guessed = set()
    wrong_attempts = 0
    max_attempts = len(HANGMAN_PICS) - 1

    while True:
        clear_screen()
        print("📱 --- MOBILE HANGMAN --- 📱\n")
        print(f"💡 HINT: {hint}")

        # Display current visual stage
        print(HANGMAN_PICS[wrong_attempts])

        # Word representation (_ _ _ _)
        display = [char if char in guessed else "_" for char in word]
        print("\nWORD: " + " ".join(display))
        print(f"LIVES LEFT: {max_attempts - wrong_attempts}")

        if guessed:
            print("USED: " + ", ".join(sorted(guessed)))

        # Check win condition
        if "_" not in display:
            print("\n🎉 WINNER! You guessed the word correctly!")
            break

        # Check loss condition
        if wrong_attempts >= max_attempts:
            print("\n💀 GAME OVER! You ran out of lives.")
            print(f"The correct word was: {word}")
            break

        # Input guess from mobile touch keyboard
        guess = input("\nEnter a letter: ").upper().strip()

        # Input check
        if len(guess) != 1 or not guess.isalpha():
            input("\n⚠️ Enter a single letter! (Press Enter to continue)")
            continue

        if guess in guessed:
            input(
                f"\n⚠️ Letter '{guess}' already tried! (Press Enter to continue)"
            )
            continue

        guessed.add(guess)

        if guess not in word:
            wrong_attempts += 1


if __name__ == "__main__":
    start_game()
