# ⚡ Project 4: Array Statistics

## Overview
Compute statistics on arrays learning pointers and arrays.

## Learning Objectives
- Arrays (C-style and std::array)
- Pointers introduction
- Functions with arrays
- std::vector basics

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <array>
#include <algorithm>
#include <numeric>
#include <cmath>

class Statistics {
public:
    // Using vector (preferred in modern C++)
    static double mean(const std::vector<double>& data) {
        if (data.empty()) return 0.0;
        return std::accumulate(data.begin(), data.end(), 0.0) / data.size();
    }
    
    static double median(std::vector<double> data) {
        if (data.empty()) return 0.0;
        
        std::sort(data.begin(), data.end());
        size_t n = data.size();
        
        if (n % 2 == 0) {
            return (data[n/2 - 1] + data[n/2]) / 2.0;
        }
        return data[n/2];
    }
    
    static double variance(const std::vector<double>& data) {
        if (data.size() < 2) return 0.0;
        
        double m = mean(data);
        double sum = 0.0;
        
        for (const auto& x : data) {
            sum += (x - m) * (x - m);
        }
        
        return sum / (data.size() - 1);
    }
    
    static double stddev(const std::vector<double>& data) {
        return std::sqrt(variance(data));
    }
    
    static double min(const std::vector<double>& data) {
        if (data.empty()) return 0.0;
        return *std::min_element(data.begin(), data.end());
    }
    
    static double max(const std::vector<double>& data) {
        if (data.empty()) return 0.0;
        return *std::max_element(data.begin(), data.end());
    }
    
    // Using raw pointers (C-style)
    static double mean_ptr(const double* arr, size_t size) {
        if (size == 0) return 0.0;
        
        double sum = 0.0;
        for (size_t i = 0; i < size; i++) {
            sum += arr[i];  // or *(arr + i)
        }
        return sum / size;
    }
    
    // Using std::array (fixed size)
    template<size_t N>
    static double mean_array(const std::array<double, N>& arr) {
        return std::accumulate(arr.begin(), arr.end(), 0.0) / N;
    }
};

void printStats(const std::vector<double>& data) {
    std::cout << "\n📊 Statistics:\n";
    std::cout << "  Count:    " << data.size() << "\n";
    std::cout << "  Mean:     " << Statistics::mean(data) << "\n";
    std::cout << "  Median:   " << Statistics::median(data) << "\n";
    std::cout << "  Std Dev:  " << Statistics::stddev(data) << "\n";
    std::cout << "  Min:      " << Statistics::min(data) << "\n";
    std::cout << "  Max:      " << Statistics::max(data) << "\n";
}

int main() {
    // Using vector
    std::vector<double> data = {12.5, 7.3, 9.1, 15.8, 6.2, 11.4, 8.9};
    
    std::cout << "Data: ";
    for (const auto& x : data) {
        std::cout << x << " ";
    }
    
    printStats(data);
    
    // Using C-style array with pointers
    double c_array[] = {1.0, 2.0, 3.0, 4.0, 5.0};
    size_t size = sizeof(c_array) / sizeof(c_array[0]);
    
    std::cout << "\nC-array mean (via pointer): " 
              << Statistics::mean_ptr(c_array, size) << "\n";
    
    // Using std::array
    std::array<double, 5> std_array = {10.0, 20.0, 30.0, 40.0, 50.0};
    std::cout << "std::array mean: " 
              << Statistics::mean_array(std_array) << "\n";
    
    return 0;
}
```

## Key Concepts
- **std::vector**: Dynamic array (preferred)
- **std::array**: Fixed-size array
- **Pointers**: `*ptr` dereference, `arr[i]` = `*(arr + i)`
- **Range-based for**: `for (const auto& x : data)`
