# ⚡ Project 8: File Encryption

## Overview
Build file encryption using XOR and file streams.

## Learning Objectives
- File streams (fstream)
- Binary I/O
- Bitwise operations
- Command-line arguments

## Implementation

```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <algorithm>

class FileEncryptor {
private:
    std::vector<uint8_t> key;
    
    uint8_t xorByte(uint8_t data, size_t position) const {
        return data ^ key[position % key.size()];
    }

public:
    FileEncryptor(const std::string& password) {
        // Convert password to key bytes
        key.assign(password.begin(), password.end());
        
        // Key expansion (simple stretching)
        while (key.size() < 32) {
            size_t n = key.size();
            for (size_t i = 0; i < n && key.size() < 32; i++) {
                key.push_back(key[i] ^ static_cast<uint8_t>(i * 17));
            }
        }
    }
    
    bool encrypt(const std::string& inputPath, const std::string& outputPath) {
        std::ifstream input(inputPath, std::ios::binary);
        if (!input) {
            std::cerr << "Cannot open input file: " << inputPath << "\n";
            return false;
        }
        
        std::ofstream output(outputPath, std::ios::binary);
        if (!output) {
            std::cerr << "Cannot create output file: " << outputPath << "\n";
            return false;
        }
        
        // Read file size
        input.seekg(0, std::ios::end);
        size_t fileSize = input.tellg();
        input.seekg(0, std::ios::beg);
        
        // Process in chunks
        const size_t CHUNK_SIZE = 4096;
        std::vector<uint8_t> buffer(CHUNK_SIZE);
        size_t bytesProcessed = 0;
        
        while (input) {
            input.read(reinterpret_cast<char*>(buffer.data()), CHUNK_SIZE);
            size_t bytesRead = input.gcount();
            
            for (size_t i = 0; i < bytesRead; i++) {
                buffer[i] = xorByte(buffer[i], bytesProcessed + i);
            }
            
            output.write(reinterpret_cast<char*>(buffer.data()), bytesRead);
            bytesProcessed += bytesRead;
            
            // Progress
            int progress = static_cast<int>((bytesProcessed * 100) / fileSize);
            std::cout << "\rProgress: " << progress << "%" << std::flush;
        }
        
        std::cout << "\nProcessed " << bytesProcessed << " bytes\n";
        return true;
    }
    
    // Decrypt is same as encrypt (XOR is symmetric)
    bool decrypt(const std::string& inputPath, const std::string& outputPath) {
        return encrypt(inputPath, outputPath);
    }
};

// More secure: AES-like block cipher (simplified)
class BlockCipher {
private:
    std::array<uint8_t, 16> key;
    
    void mixBytes(std::array<uint8_t, 16>& block) {
        for (size_t i = 0; i < 16; i++) {
            block[i] ^= key[i];
            block[i] = (block[i] << 3) | (block[i] >> 5);  // Rotate
        }
    }
    
    void unmixBytes(std::array<uint8_t, 16>& block) {
        for (size_t i = 0; i < 16; i++) {
            block[i] = (block[i] >> 3) | (block[i] << 5);  // Reverse rotate
            block[i] ^= key[i];
        }
    }

public:
    BlockCipher(const std::string& password) {
        // Derive 16-byte key from password
        key.fill(0);
        for (size_t i = 0; i < password.size(); i++) {
            key[i % 16] ^= password[i];
        }
    }
    
    std::vector<uint8_t> encryptBlock(const std::vector<uint8_t>& data) {
        std::vector<uint8_t> result;
        
        for (size_t i = 0; i < data.size(); i += 16) {
            std::array<uint8_t, 16> block{};
            size_t blockSize = std::min(size_t(16), data.size() - i);
            std::copy_n(data.begin() + i, blockSize, block.begin());
            
            // Pad if necessary
            if (blockSize < 16) {
                block[blockSize] = 0x80;  // Padding marker
            }
            
            mixBytes(block);
            result.insert(result.end(), block.begin(), block.end());
        }
        
        return result;
    }
};

int main(int argc, char* argv[]) {
    if (argc < 4) {
        std::cout << "Usage: " << argv[0] << " <encrypt|decrypt> <input> <output>\n";
        std::cout << "Example: " << argv[0] << " encrypt secret.txt secret.enc\n";
        return 1;
    }
    
    std::string mode = argv[1];
    std::string input = argv[2];
    std::string output = argv[3];
    
    std::cout << "Enter password: ";
    std::string password;
    std::getline(std::cin, password);
    
    if (password.empty()) {
        std::cerr << "Password cannot be empty\n";
        return 1;
    }
    
    FileEncryptor encryptor(password);
    
    bool success;
    if (mode == "encrypt") {
        success = encryptor.encrypt(input, output);
    } else if (mode == "decrypt") {
        success = encryptor.decrypt(input, output);
    } else {
        std::cerr << "Unknown mode: " << mode << "\n";
        return 1;
    }
    
    return success ? 0 : 1;
}
```

## Key Concepts
- **fstream**: `ifstream`/`ofstream` for file I/O
- **Binary mode**: `std::ios::binary`
- **Bitwise XOR**: `^` for encryption
- **reinterpret_cast**: Type punning for binary data
