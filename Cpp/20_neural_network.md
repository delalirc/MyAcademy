# ⚡ Project 20: Neural Network

## Overview
Build a simple neural network for learning fundamentals.

## Learning Objectives
- Matrix operations
- Backpropagation
- Activation functions
- Gradient descent

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <random>
#include <functional>
#include <iomanip>

using Matrix = std::vector<std::vector<double>>;
using Vector = std::vector<double>;

// Matrix utilities
Matrix createMatrix(int rows, int cols, double val = 0) {
    return Matrix(rows, Vector(cols, val));
}

Matrix randomMatrix(int rows, int cols, double scale = 1.0) {
    static std::mt19937 gen(42);
    std::normal_distribution<> dist(0, scale);
    
    Matrix m(rows, Vector(cols));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            m[i][j] = dist(gen);
        }
    }
    return m;
}

Matrix multiply(const Matrix& a, const Matrix& b) {
    int m = a.size(), n = b[0].size(), k = b.size();
    Matrix c(m, Vector(n, 0));
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            for (int p = 0; p < k; p++) {
                c[i][j] += a[i][p] * b[p][j];
            }
        }
    }
    return c;
}

Matrix transpose(const Matrix& m) {
    int rows = m.size(), cols = m[0].size();
    Matrix t(cols, Vector(rows));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            t[j][i] = m[i][j];
        }
    }
    return t;
}

Matrix add(const Matrix& a, const Matrix& b) {
    int rows = a.size(), cols = a[0].size();
    Matrix c(rows, Vector(cols));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            c[i][j] = a[i][j] + b[i][j];
        }
    }
    return c;
}

Matrix subtract(const Matrix& a, const Matrix& b) {
    int rows = a.size(), cols = a[0].size();
    Matrix c(rows, Vector(cols));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            c[i][j] = a[i][j] - b[i][j];
        }
    }
    return c;
}

Matrix scale(const Matrix& m, double s) {
    Matrix c = m;
    for (auto& row : c) {
        for (auto& val : row) {
            val *= s;
        }
    }
    return c;
}

Matrix hadamard(const Matrix& a, const Matrix& b) {
    int rows = a.size(), cols = a[0].size();
    Matrix c(rows, Vector(cols));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            c[i][j] = a[i][j] * b[i][j];
        }
    }
    return c;
}

// Activation functions
double sigmoid(double x) { return 1.0 / (1.0 + std::exp(-x)); }
double sigmoidDerivative(double x) { return x * (1 - x); }

double relu(double x) { return x > 0 ? x : 0; }
double reluDerivative(double x) { return x > 0 ? 1 : 0; }

Matrix applyFunc(const Matrix& m, std::function<double(double)> f) {
    Matrix c = m;
    for (auto& row : c) {
        for (auto& val : row) {
            val = f(val);
        }
    }
    return c;
}

// Neural Network Layer
struct Layer {
    Matrix weights;
    Matrix biases;
    Matrix output;
    Matrix input;
    Matrix zValues;  // Pre-activation
    
    Layer(int inputSize, int outputSize) {
        // Xavier initialization
        double scale = std::sqrt(2.0 / (inputSize + outputSize));
        weights = randomMatrix(inputSize, outputSize, scale);
        biases = createMatrix(1, outputSize, 0.1);
    }
    
    Matrix forward(const Matrix& in) {
        input = in;
        zValues = multiply(in, weights);
        
        // Add bias to each row
        for (size_t i = 0; i < zValues.size(); i++) {
            for (size_t j = 0; j < zValues[0].size(); j++) {
                zValues[i][j] += biases[0][j];
            }
        }
        
        output = applyFunc(zValues, sigmoid);
        return output;
    }
    
    Matrix backward(const Matrix& gradient, double lr) {
        // Compute local gradient
        Matrix dOutput = applyFunc(output, sigmoidDerivative);
        Matrix delta = hadamard(gradient, dOutput);
        
        // Compute gradients for weights and biases
        Matrix dWeights = multiply(transpose(input), delta);
        
        // Update weights and biases
        weights = subtract(weights, scale(dWeights, lr));
        
        for (size_t j = 0; j < biases[0].size(); j++) {
            double sumDelta = 0;
            for (size_t i = 0; i < delta.size(); i++) {
                sumDelta += delta[i][j];
            }
            biases[0][j] -= lr * sumDelta;
        }
        
        // Return gradient for previous layer
        return multiply(delta, transpose(weights));
    }
};

// Neural Network
class NeuralNetwork {
    std::vector<Layer> layers;
    
public:
    NeuralNetwork(std::vector<int> topology) {
        for (size_t i = 0; i < topology.size() - 1; i++) {
            layers.emplace_back(topology[i], topology[i + 1]);
        }
    }
    
    Matrix forward(const Matrix& input) {
        Matrix current = input;
        for (auto& layer : layers) {
            current = layer.forward(current);
        }
        return current;
    }
    
    void backward(const Matrix& expected, double lr) {
        Matrix error = subtract(layers.back().output, expected);
        
        for (int i = layers.size() - 1; i >= 0; i--) {
            error = layers[i].backward(error, lr);
        }
    }
    
    double loss(const Matrix& output, const Matrix& expected) {
        double sum = 0;
        for (size_t i = 0; i < output.size(); i++) {
            for (size_t j = 0; j < output[0].size(); j++) {
                double diff = output[i][j] - expected[i][j];
                sum += diff * diff;
            }
        }
        return sum / (output.size() * output[0].size());
    }
    
    void train(const Matrix& inputs, const Matrix& targets, 
               int epochs, double lr) {
        for (int epoch = 0; epoch < epochs; epoch++) {
            Matrix output = forward(inputs);
            backward(targets, lr);
            
            if (epoch % 100 == 0) {
                double l = loss(output, targets);
                std::cout << "Epoch " << std::setw(4) << epoch 
                          << " Loss: " << std::fixed << std::setprecision(6) << l << "\n";
            }
        }
    }
};

int main() {
    std::cout << "Neural Network Demo - XOR Problem\n\n";
    
    // XOR dataset
    Matrix inputs = {
        {0, 0},
        {0, 1},
        {1, 0},
        {1, 1}
    };
    
    Matrix targets = {
        {0},
        {1},
        {1},
        {0}
    };
    
    // Network: 2 inputs -> 4 hidden -> 1 output
    NeuralNetwork nn({2, 4, 1});
    
    std::cout << "Training...\n";
    nn.train(inputs, targets, 1000, 0.5);
    
    std::cout << "\nResults:\n";
    Matrix output = nn.forward(inputs);
    
    for (size_t i = 0; i < inputs.size(); i++) {
        std::cout << inputs[i][0] << " XOR " << inputs[i][1] 
                  << " = " << std::fixed << std::setprecision(4) << output[i][0]
                  << " (expected: " << targets[i][0] << ")\n";
    }
    
    return 0;
}
```

## Key Concepts
- **Forward propagation**: Input → Output
- **Backpropagation**: Gradient descent
- **Sigmoid activation**: Non-linearity
- **MSE loss**: Error measurement
- **Xavier init**: Weight initialization
