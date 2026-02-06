# ⚡ Project 18: Regex Engine

## Overview
Build a simple regex engine with Thompson's NFA.

## Learning Objectives
- Finite state machines
- Pattern matching algorithms
- Graph representations
- Recursive parsing

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <set>
#include <memory>
#include <optional>

// NFA State
struct State {
    bool isEnd = false;
    char matchChar = '\0';       // '\0' for epsilon
    bool matchAny = false;       // '.' matches any
    State* next1 = nullptr;      // Primary transition
    State* next2 = nullptr;      // Split transition (for |, *, +)
    
    State() = default;
    State(char c) : matchChar(c) {}
};

// NFA Fragment for construction
struct Fragment {
    State* start;
    std::vector<State**> dangling;  // Pointers to patch
    
    Fragment(State* s) : start(s) {}
    Fragment(State* s, std::vector<State**> d) : start(s), dangling(std::move(d)) {}
};

// Regex compiler (pattern -> NFA)
class Regex {
    std::vector<std::unique_ptr<State>> states;
    State* start = nullptr;
    std::string pattern;
    size_t pos = 0;
    
public:
    Regex(const std::string& pat) : pattern(pat) {
        compile();
    }
    
    bool match(const std::string& text) {
        return matchImpl(text, 0, start);
    }
    
    std::optional<std::pair<size_t, size_t>> search(const std::string& text) {
        for (size_t i = 0; i < text.size(); i++) {
            for (size_t len = 1; len <= text.size() - i; len++) {
                std::string sub = text.substr(i, len);
                if (matchExact(sub)) {
                    return std::make_pair(i, len);
                }
            }
        }
        return std::nullopt;
    }

private:
    State* newState() {
        states.push_back(std::make_unique<State>());
        return states.back().get();
    }
    
    State* newState(char c) {
        states.push_back(std::make_unique<State>(c));
        return states.back().get();
    }
    
    void patch(std::vector<State**>& dangling, State* s) {
        for (State** p : dangling) {
            *p = s;
        }
        dangling.clear();
    }
    
    void compile() {
        pos = 0;
        auto frag = parseExpr();
        
        State* end = newState();
        end->isEnd = true;
        patch(frag.dangling, end);
        
        start = frag.start;
    }
    
    // expr = term ('|' term)*
    Fragment parseExpr() {
        auto left = parseTerm();
        
        while (pos < pattern.size() && pattern[pos] == '|') {
            pos++;  // consume '|'
            auto right = parseTerm();
            
            State* split = newState();
            split->next1 = left.start;
            split->next2 = right.start;
            
            std::vector<State**> dangling;
            dangling.insert(dangling.end(), left.dangling.begin(), left.dangling.end());
            dangling.insert(dangling.end(), right.dangling.begin(), right.dangling.end());
            
            left = Fragment(split, dangling);
        }
        
        return left;
    }
    
    // term = factor+
    Fragment parseTerm() {
        Fragment result = parseFactor();
        
        while (pos < pattern.size() && 
               pattern[pos] != '|' && 
               pattern[pos] != ')') {
            auto next = parseFactor();
            patch(result.dangling, next.start);
            result.dangling = next.dangling;
        }
        
        return result;
    }
    
    // factor = atom ('*' | '+' | '?')?
    Fragment parseFactor() {
        auto atom = parseAtom();
        
        if (pos < pattern.size()) {
            if (pattern[pos] == '*') {
                pos++;
                // zero or more
                State* split = newState();
                split->next1 = atom.start;
                patch(atom.dangling, split);
                
                return Fragment(split, {&split->next2});
            }
            else if (pattern[pos] == '+') {
                pos++;
                // one or more
                State* split = newState();
                split->next1 = atom.start;
                patch(atom.dangling, split);
                
                return Fragment(atom.start, {&split->next2});
            }
            else if (pattern[pos] == '?') {
                pos++;
                // zero or one
                State* split = newState();
                split->next1 = atom.start;
                
                std::vector<State**> dangling = atom.dangling;
                dangling.push_back(&split->next2);
                
                return Fragment(split, dangling);
            }
        }
        
        return atom;
    }
    
    // atom = '(' expr ')' | '.' | literal
    Fragment parseAtom() {
        if (pos >= pattern.size()) {
            State* s = newState();
            return Fragment(s, {&s->next1});
        }
        
        if (pattern[pos] == '(') {
            pos++;  // consume '('
            auto frag = parseExpr();
            if (pos < pattern.size() && pattern[pos] == ')') {
                pos++;  // consume ')'
            }
            return frag;
        }
        
        if (pattern[pos] == '.') {
            pos++;
            State* s = newState();
            s->matchAny = true;
            return Fragment(s, {&s->next1});
        }
        
        if (pattern[pos] == '\\' && pos + 1 < pattern.size()) {
            pos++;  // consume '\'
        }
        
        char c = pattern[pos++];
        State* s = newState(c);
        return Fragment(s, {&s->next1});
    }
    
    bool matchExact(const std::string& text) {
        std::set<State*> current;
        addEpsilonClosure(current, start);
        
        for (char c : text) {
            std::set<State*> next;
            
            for (State* s : current) {
                if (s->matchChar == c || s->matchAny) {
                    addEpsilonClosure(next, s->next1);
                }
            }
            
            current = next;
        }
        
        for (State* s : current) {
            if (s->isEnd) return true;
        }
        return false;
    }
    
    void addEpsilonClosure(std::set<State*>& states, State* s) {
        if (!s || states.count(s)) return;
        
        if (s->matchChar == '\0' && !s->matchAny) {
            // Epsilon state
            states.insert(s);
            if (s->next1) addEpsilonClosure(states, s->next1);
            if (s->next2) addEpsilonClosure(states, s->next2);
        } else {
            states.insert(s);
        }
    }
    
    bool matchImpl(const std::string& text, size_t textPos, State* state) {
        if (!state) return false;
        if (state->isEnd) return textPos == text.size();
        
        // Epsilon transition
        if (state->matchChar == '\0' && !state->matchAny) {
            bool r1 = state->next1 && matchImpl(text, textPos, state->next1);
            bool r2 = state->next2 && matchImpl(text, textPos, state->next2);
            return r1 || r2;
        }
        
        // Match character
        if (textPos < text.size()) {
            if (state->matchAny || state->matchChar == text[textPos]) {
                return matchImpl(text, textPos + 1, state->next1);
            }
        }
        
        return false;
    }
};

int main() {
    std::cout << "Regex Engine Demo\n\n";
    
    // Test cases
    std::vector<std::pair<std::string, std::vector<std::string>>> tests = {
        {"ab", {"ab", "abc", "aab", "a", "b"}},
        {"a*b", {"b", "ab", "aab", "aaab", "a", "ba"}},
        {"a+b", {"ab", "aab", "aaab", "b", "a"}},
        {"a?b", {"b", "ab", "aab", "a"}},
        {"a|b", {"a", "b", "ab", "c"}},
        {"(ab)+", {"ab", "abab", "ababab", "a", "b", ""}},
        {"a.c", {"abc", "adc", "a1c", "ac", "abbc"}},
        {"(a|b)*c", {"c", "ac", "bc", "aac", "abc", "bac", "ab"}}
    };
    
    for (const auto& [pattern, cases] : tests) {
        std::cout << "Pattern: /" << pattern << "/\n";
        Regex re(pattern);
        
        for (const std::string& text : cases) {
            bool result = re.match(text);
            std::cout << "  \"" << text << "\" -> " 
                      << (result ? "MATCH" : "no match") << "\n";
        }
        std::cout << "\n";
    }
    
    // Search example
    std::cout << "Search example:\n";
    Regex searchRe("ab+");
    std::string text = "xxxabbbyyyy";
    
    if (auto result = searchRe.search(text)) {
        auto [pos, len] = *result;
        std::cout << "Found \"" << text.substr(pos, len) 
                  << "\" at position " << pos << "\n";
    }
    
    return 0;
}
```

## Key Concepts
- **NFA**: Non-deterministic finite automaton
- **Thompson's construction**: Regex to NFA
- **Epsilon closure**: States reachable without input
- **Pattern syntax**: `*`, `+`, `?`, `|`, `()`, `.`
