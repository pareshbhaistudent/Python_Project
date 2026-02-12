# Python_Project
# Number Guessing Game Rock Paper Scissor Game in Python.
import random

print("Welcome to Number Guessing Game!")
print("I have selected a number between 1 and 50.")

number = random.randint(1, 50)
attempts = 0

while True:
    guess = int(input("Enter your guess: "))
    attempts += 1

    if guess < number:
        print("Too Low! Try again.")
    elif guess > number:
        print("Too High! Try again.")
    else:
        print(f"Congratulations! You guessed the number in {attempts} attempts.")
        break
