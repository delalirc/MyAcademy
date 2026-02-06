# ⚡ Project 3: Number Guessing Game

## Overview
Build a guessing game with random numbers and loops.

## Learning Objectives
- Random number generation
- Loops (while, for, do-while)
- Comparison operators
- Input validation

## Implementation

```cpp
#include <iostream>
#include <random>
#include <chrono>

class GuessingGame {
private:
    int secret;
    int attempts;
    int maxAttempts;
    int minRange;
    int maxRange;
    
public:
    GuessingGame(int min = 1, int max = 100, int maxTries = 10)
        : attempts(0), maxAttempts(maxTries), minRange(min), maxRange(max) {
        // Modern random number generation
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<> dist(min, max);
        secret = dist(gen);
    }
    
    enum class Result { TooLow, TooHigh, Correct, Invalid };
    
    Result guess(int value) {
        attempts++;
        
        if (value < minRange || value > maxRange) {
            return Result::Invalid;
        }
        
        if (value < secret) return Result::TooLow;
        if (value > secret) return Result::TooHigh;
        return Result::Correct;
    }
    
    int getAttempts() const { return attempts; }
    int getRemainingAttempts() const { return maxAttempts - attempts; }
    bool hasAttemptsLeft() const { return attempts < maxAttempts; }
    int getSecret() const { return secret; }
    
    std::string getHint() const {
        if (attempts < 3) return "";
        
        if (secret % 2 == 0) {
            return "Hint: The number is even";
        } else {
            return "Hint: The number is odd";
        }
    }
};

int main() {
    std::cout << "🎮 Number Guessing Game\n";
    std::cout << "========================\n\n";
    
    GuessingGame game(1, 100, 7);
    
    std::cout << "I'm thinking of a number between 1 and 100.\n";
    std::cout << "You have " << game.getRemainingAttempts() << " attempts.\n\n";
    
    while (game.hasAttemptsLeft()) {
        std::cout << "Attempt " << (game.getAttempts() + 1) << ": ";
        
        int guess;
        if (!(std::cin >> guess)) {
            std::cin.clear();
            std::cin.ignore(10000, '\n');
            std::cout << "Please enter a valid number.\n";
            continue;
        }
        
        auto result = game.guess(guess);
        
        switch (result) {
            case GuessingGame::Result::TooLow:
                std::cout << "📉 Too low!\n";
                break;
            case GuessingGame::Result::TooHigh:
                std::cout << "📈 Too high!\n";
                break;
            case GuessingGame::Result::Correct:
                std::cout << "🎉 Correct! You got it in " 
                          << game.getAttempts() << " attempts!\n";
                return 0;
            case GuessingGame::Result::Invalid:
                std::cout << "Please guess between 1 and 100.\n";
                break;
        }
        
        std::string hint = game.getHint();
        if (!hint.empty()) {
            std::cout << hint << "\n";
        }
        
        std::cout << "Remaining attempts: " << game.getRemainingAttempts() << "\n\n";
    }
    
    std::cout << "😢 Game over! The number was " << game.getSecret() << "\n";
    
    return 0;
}
```

## Key Concepts
- **std::random_device**: True random seed
- **std::mt19937**: Mersenne Twister RNG
- **enum class**: Scoped enumerations
- **const member functions**: Don't modify state
