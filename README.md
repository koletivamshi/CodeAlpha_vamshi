# CodeAlpha_vamshi
import random

words = ["python", "planet", "guitar", "jungle", "puzzle"]
word = random.choice(words)

guessed_letters = []
incorrect_guesses = 0
max_incorrect_guesses = 6

print("Welcome to Hangman!")

while incorrect_guesses < max_incorrect_guesses:
    # Show guessed and hidden letters
    display = ""
    for letter in word:
        if letter in guessed_letters:
            display += letter + " "
        else:
            display += "_ "

    print("\nWord:", display)
    print("Guessed letters:", guessed_letters)
    print("Incorrect guesses left:", max_incorrect_guesses - incorrect_guesses)

    guess = input("Guess a letter: ").lower()

    if len(guess) != 1 or not guess.isalpha():
        print("Please enter one valid letter.")
    elif guess in guessed_letters:
        print("You already guessed that letter.")
    else:
        guessed_letters.append(guess)

        if guess in word:
            print("Correct!")
        else:
            incorrect_guesses += 1
            print("Incorrect!")

    # Check if every letter in the word was guessed
    won = True
    for letter in word:
        if letter not in guessed_letters:
            won = False

    if won:
        print("\nYou won! The word was:", word)
        break

if incorrect_guesses == max_incorrect_guesses:
    print("\nGame over! The word was:", word)
