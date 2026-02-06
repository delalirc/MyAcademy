# 🎲 Number Guessing

**Level:** Foundations | **Time:** 1-2 hours | **Prerequisites:** Loops, random

## 🎯 Objectives

Build a guessing game:
- Random numbers
- Loops and conditionals
- User input

## 📋 Requirements

- [ ] Generate random number
- [ ] Get user guesses
- [ ] Provide hints
- [ ] Track attempts

## 📝 Implementation

```cpp
#include <iostream>
#include <random>
#include <limits>

class GuessingGame {
private:
    int secretNumber;
    int attempts;
    int maxAttempts;
    int minRange;
    int maxRange;
    
public:
    GuessingGame(int min = 1, int max = 100, int maxTries = 10)
        : attempts(0), maxAttempts(maxTries), minRange(min), maxRange(max) {
        // Modern C++ random number generation
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<> dis(min, max);
        secretNumber = dis(gen);
    }
    
    enum class GuessResult {
        TooLow,
        TooHigh,
        Correct,
        Invalid
    };
    
    GuessResult makeGuess(int guess) {
        attempts++;
        
        if (guess < minRange || guess > maxRange) {
            return GuessResult::Invalid;
        }
        
        if (guess < secretNumber) {
            return GuessResult::TooLow;
        } else if (guess > secretNumber) {
            return GuessResult::TooHigh;
        } else {
            return GuessResult::Correct;
        }
    }
    
    int getAttempts() const { return attempts; }
    int getRemainingAttempts() const { return maxAttempts - attempts; }
    bool hasAttemptsLeft() const { return attempts < maxAttempts; }
    int getSecret() const { return secretNumber; }
};

int main() {
    std::cout << "🎲 Number Guessing Game" << std::endl;
    std::cout << "=======================" << std::endl;
    
    GuessingGame game(1, 100, 7);
    
    std::cout << "I'm thinking of a number between 1 and 100." << std::endl;
    std::cout << "You have 7 attempts. Good luck!" << std::endl;
    
    while (game.hasAttemptsLeft()) {
        std::cout << "\nAttempts remaining: " << game.getRemainingAttempts() << std::endl;
        std::cout << "Enter your guess: ";
        
        int guess;
        if (!(std::cin >> guess)) {
            std::cout << "Please enter a valid number!" << std::endl;
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            continue;
        }
        
        auto result = game.makeGuess(guess);
        
        switch (result) {
            case GuessingGame::GuessResult::TooLow:
                std::cout << "📉 Too low! Try higher." << std::endl;
                break;
            case GuessingGame::GuessResult::TooHigh:
                std::cout << "📈 Too high! Try lower." << std::endl;
                break;
            case GuessingGame::GuessResult::Correct:
                std::cout << "🎉 Correct! You won in " 
                          << game.getAttempts() << " attempts!" << std::endl;
                return 0;
            case GuessingGame::GuessResult::Invalid:
                std::cout << "Please guess between 1 and 100." << std::endl;
                break;
        }
    }
    
    std::cout << "\n😔 Game over! The number was " << game.getSecret() << std::endl;
    return 0;
}
```

## 🎓 Key Concepts

- Class definition
- Constructor with initializer list
- Enum class (scoped enum)
- Random number generation (C++11)
- Const member functions
