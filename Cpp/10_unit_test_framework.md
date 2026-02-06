# ⚡ Project 10: Unit Test Framework

## Overview
Build a simple test framework with macros and exceptions.

## Learning Objectives
- Macros for DSL
- Exception handling
- Template metaprogramming
- Test organization

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <functional>
#include <sstream>
#include <chrono>

// Test result
struct TestResult {
    std::string name;
    bool passed;
    std::string message;
    double duration_ms;
};

// Assertion exception
class AssertionError : public std::exception {
    std::string msg;
public:
    AssertionError(const std::string& message) : msg(message) {}
    const char* what() const noexcept override { return msg.c_str(); }
};

// Test case
struct TestCase {
    std::string name;
    std::function<void()> func;
};

// Test suite
class TestSuite {
    std::string name;
    std::vector<TestCase> tests;
    std::function<void()> setup;
    std::function<void()> teardown;
    
public:
    TestSuite(const std::string& n) : name(n) {}
    
    void setSetup(std::function<void()> fn) { setup = fn; }
    void setTeardown(std::function<void()> fn) { teardown = fn; }
    
    void addTest(const std::string& testName, std::function<void()> testFunc) {
        tests.push_back({testName, testFunc});
    }
    
    std::vector<TestResult> run() {
        std::vector<TestResult> results;
        
        std::cout << "\n=== " << name << " ===\n";
        
        for (const auto& test : tests) {
            TestResult result{test.name, false, "", 0};
            
            auto start = std::chrono::high_resolution_clock::now();
            
            try {
                if (setup) setup();
                test.func();
                if (teardown) teardown();
                
                result.passed = true;
                std::cout << "  ✓ " << test.name << "\n";
            } catch (const AssertionError& e) {
                result.message = e.what();
                std::cout << "  ✗ " << test.name << ": " << e.what() << "\n";
            } catch (const std::exception& e) {
                result.message = std::string("Exception: ") + e.what();
                std::cout << "  ✗ " << test.name << ": Exception: " << e.what() << "\n";
            }
            
            auto end = std::chrono::high_resolution_clock::now();
            result.duration_ms = std::chrono::duration<double, std::milli>(end - start).count();
            
            results.push_back(result);
        }
        
        return results;
    }
};

// Test registry
class TestRegistry {
    std::vector<TestSuite*> suites;
    static TestRegistry* instance;
    
public:
    static TestRegistry& get() {
        if (!instance) instance = new TestRegistry();
        return *instance;
    }
    
    void addSuite(TestSuite* suite) {
        suites.push_back(suite);
    }
    
    int runAll() {
        int totalPassed = 0;
        int totalFailed = 0;
        double totalTime = 0;
        
        for (auto* suite : suites) {
            auto results = suite->run();
            for (const auto& r : results) {
                if (r.passed) totalPassed++;
                else totalFailed++;
                totalTime += r.duration_ms;
            }
        }
        
        std::cout << "\n========================================\n";
        std::cout << "Results: " << totalPassed << " passed, " 
                  << totalFailed << " failed\n";
        std::cout << "Time: " << totalTime << "ms\n";
        
        return totalFailed == 0 ? 0 : 1;
    }
};

TestRegistry* TestRegistry::instance = nullptr;

// Assertion macros
#define ASSERT_TRUE(expr) \
    if (!(expr)) throw AssertionError( \
        std::string(__FILE__) + ":" + std::to_string(__LINE__) + \
        " - ASSERT_TRUE(" #expr ") failed")

#define ASSERT_FALSE(expr) \
    if (expr) throw AssertionError( \
        std::string(__FILE__) + ":" + std::to_string(__LINE__) + \
        " - ASSERT_FALSE(" #expr ") failed")

#define ASSERT_EQ(expected, actual) \
    if ((expected) != (actual)) { \
        std::ostringstream ss; \
        ss << __FILE__ << ":" << __LINE__ << " - ASSERT_EQ failed: " \
           << "expected " << (expected) << ", got " << (actual); \
        throw AssertionError(ss.str()); \
    }

#define ASSERT_NE(val1, val2) \
    if ((val1) == (val2)) throw AssertionError( \
        std::string(__FILE__) + ":" + std::to_string(__LINE__) + \
        " - ASSERT_NE failed: values are equal")

#define ASSERT_THROWS(expr, ExceptionType) \
    try { \
        expr; \
        throw AssertionError(std::string(__FILE__) + ":" + std::to_string(__LINE__) + \
            " - Expected exception " #ExceptionType " not thrown"); \
    } catch (const ExceptionType&) { } \
    catch (...) { \
        throw AssertionError(std::string(__FILE__) + ":" + std::to_string(__LINE__) + \
            " - Wrong exception type thrown"); \
    }

// Test definition macros
#define TEST_SUITE(name) \
    TestSuite suite_##name(#name); \
    struct SuiteReg_##name { \
        SuiteReg_##name() { TestRegistry::get().addSuite(&suite_##name); } \
    } suite_reg_##name;

#define TEST(suite, name) \
    void test_##suite##_##name(); \
    struct TestReg_##suite##_##name { \
        TestReg_##suite##_##name() { suite_##suite.addTest(#name, test_##suite##_##name); } \
    } test_reg_##suite##_##name; \
    void test_##suite##_##name()

// Example usage
TEST_SUITE(Math)

TEST(Math, Addition) {
    ASSERT_EQ(4, 2 + 2);
    ASSERT_EQ(0, -1 + 1);
}

TEST(Math, Division) {
    ASSERT_EQ(2.0, 4.0 / 2.0);
}

TEST(Math, DivisionByZero) {
    auto divide = [](int a, int b) {
        if (b == 0) throw std::runtime_error("Division by zero");
        return a / b;
    };
    
    ASSERT_THROWS(divide(1, 0), std::runtime_error);
}

TEST_SUITE(String)

TEST(String, Length) {
    std::string s = "hello";
    ASSERT_EQ(5, s.length());
}

TEST(String, Empty) {
    std::string s;
    ASSERT_TRUE(s.empty());
    s = "x";
    ASSERT_FALSE(s.empty());
}

int main() {
    return TestRegistry::get().runAll();
}
```

## Key Concepts
- **Macros**: `#define` for test DSL
- **Static registration**: Tests register at startup
- **Exception-based assertions**: Throw on failure
- **Timing**: `std::chrono` for performance
