import random

# Scope: Use a small list of 5 predefined words
word_list = ["python", "coding", "alpha", "intern", "github"]
secret_word = random.choice(word_list)

guessed_letters = []
incorrect_guesses = 0
max_attempts = 6  # Scope: Limit incorrect guesses to 6

print("--- Welcome to the Hangman Game ---")

# Scope: Basic console input/output without graphics
while incorrect_guesses < max_attempts:
    # Display the current word state
    displayed_word = ""
    for letter in secret_word:
        if letter in guessed_letters:
            displayed_word += letter + " "
        else:
            displayed_word += "_ "
            
    print(f"\nWord: {displayed_word.strip()}")
    print(f"Attempts left: {max_attempts - incorrect_guesses}")
    
    # Check if the player won
    if "_" not in displayed_word:
        print("\nCongratulations! You won!")
        break
        
    # Get user guess
    guess = input("Guess a letter: ").lower()
    
    # Input validation
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter a single valid letter.")
        continue
    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue
        
    guessed_letters.append(guess)
    
    # Check if letter is in the secret word
    if guess in secret_word:
        print("Good guess!")
    else:
        print("Incorrect guess!")
        incorrect_guesses += 1

if incorrect_guesses == max_attempts:
    print(f"\nGame Over! The correct word was: {secret_word}")
