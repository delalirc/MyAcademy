# ⚡ Project 15: Simple Database

## Overview
Build a key-value database with file persistence.

## Learning Objectives
- File I/O operations
- Serialization/deserialization
- Index structures
- ACID properties basics

## Implementation

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <map>
#include <vector>
#include <optional>
#include <filesystem>
#include <mutex>
#include <shared_mutex>

namespace fs = std::filesystem;

class SimpleDB {
private:
    std::string dataFile;
    std::string indexFile;
    std::map<std::string, size_t> index;  // key -> file offset
    mutable std::shared_mutex rwMutex;
    
    struct Record {
        std::string key;
        std::string value;
        bool deleted = false;
        
        std::string serialize() const {
            return std::to_string(deleted ? 1 : 0) + "|" +
                   std::to_string(key.size()) + "|" + key + "|" +
                   std::to_string(value.size()) + "|" + value + "\n";
        }
        
        static std::optional<Record> deserialize(const std::string& line) {
            if (line.empty()) return std::nullopt;
            
            Record r;
            size_t pos = 0;
            
            // Parse deleted flag
            size_t sep = line.find('|', pos);
            r.deleted = line.substr(pos, sep - pos) == "1";
            pos = sep + 1;
            
            // Parse key
            sep = line.find('|', pos);
            size_t keyLen = std::stoul(line.substr(pos, sep - pos));
            pos = sep + 1;
            r.key = line.substr(pos, keyLen);
            pos += keyLen + 1;
            
            // Parse value
            sep = line.find('|', pos);
            size_t valLen = std::stoul(line.substr(pos, sep - pos));
            pos = sep + 1;
            r.value = line.substr(pos, valLen);
            
            return r;
        }
    };

public:
    SimpleDB(const std::string& path) 
        : dataFile(path + ".data"), indexFile(path + ".idx") {
        loadIndex();
    }
    
    ~SimpleDB() {
        saveIndex();
    }
    
    void set(const std::string& key, const std::string& value) {
        std::unique_lock lock(rwMutex);
        
        Record r{key, value, false};
        std::ofstream file(dataFile, std::ios::app);
        size_t offset = file.tellp();
        file << r.serialize();
        
        index[key] = offset;
    }
    
    std::optional<std::string> get(const std::string& key) {
        std::shared_lock lock(rwMutex);
        
        auto it = index.find(key);
        if (it == index.end()) return std::nullopt;
        
        std::ifstream file(dataFile);
        file.seekg(it->second);
        
        std::string line;
        std::getline(file, line);
        
        auto record = Record::deserialize(line);
        if (!record || record->deleted) return std::nullopt;
        
        return record->value;
    }
    
    bool remove(const std::string& key) {
        std::unique_lock lock(rwMutex);
        
        auto it = index.find(key);
        if (it == index.end()) return false;
        
        // Append tombstone
        Record r{key, "", true};
        std::ofstream file(dataFile, std::ios::app);
        file << r.serialize();
        
        index.erase(it);
        return true;
    }
    
    std::vector<std::string> keys() {
        std::shared_lock lock(rwMutex);
        
        std::vector<std::string> result;
        result.reserve(index.size());
        for (const auto& [key, _] : index) {
            result.push_back(key);
        }
        return result;
    }
    
    size_t size() {
        std::shared_lock lock(rwMutex);
        return index.size();
    }
    
    // Compact database by removing deleted entries
    void compact() {
        std::unique_lock lock(rwMutex);
        
        std::string tempFile = dataFile + ".tmp";
        std::map<std::string, size_t> newIndex;
        
        {
            std::ofstream temp(tempFile);
            for (const auto& [key, offset] : index) {
                std::ifstream file(dataFile);
                file.seekg(offset);
                
                std::string line;
                std::getline(file, line);
                
                auto record = Record::deserialize(line);
                if (record && !record->deleted) {
                    size_t newOffset = temp.tellp();
                    temp << record->serialize();
                    newIndex[key] = newOffset;
                }
            }
        }
        
        fs::remove(dataFile);
        fs::rename(tempFile, dataFile);
        index = std::move(newIndex);
        saveIndex();
    }

private:
    void loadIndex() {
        std::ifstream file(indexFile);
        if (!file) {
            // Rebuild from data file
            rebuildIndex();
            return;
        }
        
        std::string key;
        size_t offset;
        while (file >> key >> offset) {
            index[key] = offset;
        }
    }
    
    void saveIndex() {
        std::ofstream file(indexFile);
        for (const auto& [key, offset] : index) {
            file << key << " " << offset << "\n";
        }
    }
    
    void rebuildIndex() {
        std::ifstream file(dataFile);
        if (!file) return;
        
        size_t offset = 0;
        std::string line;
        
        while (std::getline(file, line)) {
            auto record = Record::deserialize(line);
            if (record) {
                if (record->deleted) {
                    index.erase(record->key);
                } else {
                    index[record->key] = offset;
                }
            }
            offset = file.tellg();
        }
    }
};

int main() {
    // Clean up any existing files
    fs::remove("test.data");
    fs::remove("test.idx");
    
    SimpleDB db("test");
    
    // Insert data
    std::cout << "Inserting data...\n";
    db.set("user:1", R"({"name": "Alice", "age": 30})");
    db.set("user:2", R"({"name": "Bob", "age": 25})");
    db.set("user:3", R"({"name": "Carol", "age": 35})");
    
    std::cout << "Database size: " << db.size() << "\n\n";
    
    // Read data
    std::cout << "Reading data:\n";
    for (const auto& key : db.keys()) {
        if (auto val = db.get(key)) {
            std::cout << key << " -> " << *val << "\n";
        }
    }
    
    // Update
    std::cout << "\nUpdating user:1...\n";
    db.set("user:1", R"({"name": "Alice Smith", "age": 31})");
    std::cout << "user:1 -> " << *db.get("user:1") << "\n";
    
    // Delete
    std::cout << "\nDeleting user:2...\n";
    db.remove("user:2");
    std::cout << "user:2 exists: " << (db.get("user:2").has_value() ? "yes" : "no") << "\n";
    std::cout << "Database size: " << db.size() << "\n";
    
    // Compact
    std::cout << "\nCompacting database...\n";
    db.compact();
    
    // Cleanup
    fs::remove("test.data");
    fs::remove("test.idx");
    
    return 0;
}
```

## Key Concepts
- **Append-only log**: New writes append to file
- **Indexing**: In-memory key -> offset map
- **Tombstones**: Mark deletions without modifying data
- **Compaction**: Remove deleted entries
- **Concurrent access**: shared_mutex for reads
