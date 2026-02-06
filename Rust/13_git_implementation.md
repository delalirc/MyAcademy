# 🦀 Project 13: Git Implementation

## Overview
Build core Git functionality: objects, trees, commits.

## Learning Objectives
- SHA-1 hashing
- Zlib compression
- File system operations
- Tree data structures

## Implementation

```rust
use sha1::{Sha1, Digest};
use flate2::{read::ZlibDecoder, write::ZlibEncoder, Compression};
use std::{fs, io::{Read, Write}, path::{Path, PathBuf}};

#[derive(Debug)]
enum Object {
    Blob(Vec<u8>),
    Tree(Vec<TreeEntry>),
    Commit(Commit),
}

#[derive(Debug)]
struct TreeEntry {
    mode: String,
    name: String,
    hash: String,
}

#[derive(Debug)]
struct Commit {
    tree: String,
    parent: Option<String>,
    author: String,
    message: String,
}

struct Repository {
    path: PathBuf,
}

impl Repository {
    fn init(path: &Path) -> std::io::Result<Self> {
        let git_dir = path.join(".git");
        fs::create_dir_all(git_dir.join("objects"))?;
        fs::create_dir_all(git_dir.join("refs/heads"))?;
        fs::write(git_dir.join("HEAD"), "ref: refs/heads/main\n")?;
        
        Ok(Self { path: path.to_path_buf() })
    }

    fn open(path: &Path) -> Option<Self> {
        if path.join(".git").exists() {
            Some(Self { path: path.to_path_buf() })
        } else {
            None
        }
    }

    fn git_dir(&self) -> PathBuf {
        self.path.join(".git")
    }

    fn object_path(&self, hash: &str) -> PathBuf {
        self.git_dir()
            .join("objects")
            .join(&hash[..2])
            .join(&hash[2..])
    }

    fn hash_object(&self, data: &[u8], obj_type: &str) -> std::io::Result<String> {
        // Create header: "type size\0"
        let header = format!("{} {}\0", obj_type, data.len());
        let mut content = header.into_bytes();
        content.extend_from_slice(data);
        
        // Calculate SHA-1
        let mut hasher = Sha1::new();
        hasher.update(&content);
        let hash = format!("{:x}", hasher.finalize());
        
        // Compress and write
        let obj_path = self.object_path(&hash);
        fs::create_dir_all(obj_path.parent().unwrap())?;
        
        let file = fs::File::create(&obj_path)?;
        let mut encoder = ZlibEncoder::new(file, Compression::default());
        encoder.write_all(&content)?;
        encoder.finish()?;
        
        Ok(hash)
    }

    fn read_object(&self, hash: &str) -> std::io::Result<Object> {
        let obj_path = self.object_path(hash);
        let file = fs::File::open(obj_path)?;
        
        let mut decoder = ZlibDecoder::new(file);
        let mut content = Vec::new();
        decoder.read_to_end(&mut content)?;
        
        // Parse header
        let null_pos = content.iter().position(|&b| b == 0).unwrap();
        let header = String::from_utf8_lossy(&content[..null_pos]);
        let parts: Vec<&str> = header.split(' ').collect();
        let obj_type = parts[0];
        let data = &content[null_pos + 1..];
        
        match obj_type {
            "blob" => Ok(Object::Blob(data.to_vec())),
            "tree" => Ok(Object::Tree(self.parse_tree(data))),
            "commit" => Ok(Object::Commit(self.parse_commit(data))),
            _ => panic!("Unknown object type"),
        }
    }

    fn parse_tree(&self, data: &[u8]) -> Vec<TreeEntry> {
        let mut entries = Vec::new();
        let mut i = 0;
        
        while i < data.len() {
            // Mode (space-separated)
            let space = data[i..].iter().position(|&b| b == b' ').unwrap();
            let mode = String::from_utf8_lossy(&data[i..i + space]).to_string();
            i += space + 1;
            
            // Name (null-terminated)
            let null = data[i..].iter().position(|&b| b == 0).unwrap();
            let name = String::from_utf8_lossy(&data[i..i + null]).to_string();
            i += null + 1;
            
            // Hash (20 bytes)
            let hash = hex::encode(&data[i..i + 20]);
            i += 20;
            
            entries.push(TreeEntry { mode, name, hash });
        }
        
        entries
    }

    fn parse_commit(&self, data: &[u8]) -> Commit {
        let text = String::from_utf8_lossy(data);
        let mut tree = String::new();
        let mut parent = None;
        let mut author = String::new();
        let mut message = String::new();
        
        let mut in_message = false;
        for line in text.lines() {
            if in_message {
                if !message.is_empty() {
                    message.push('\n');
                }
                message.push_str(line);
            } else if line.is_empty() {
                in_message = true;
            } else if let Some(value) = line.strip_prefix("tree ") {
                tree = value.to_string();
            } else if let Some(value) = line.strip_prefix("parent ") {
                parent = Some(value.to_string());
            } else if let Some(value) = line.strip_prefix("author ") {
                author = value.to_string();
            }
        }
        
        Commit { tree, parent, author, message }
    }

    fn write_tree(&self, path: &Path) -> std::io::Result<String> {
        let mut entries: Vec<(String, String, String)> = Vec::new();
        
        for entry in fs::read_dir(path)? {
            let entry = entry?;
            let name = entry.file_name().to_string_lossy().to_string();
            
            if name == ".git" {
                continue;
            }
            
            let entry_path = entry.path();
            let (mode, hash) = if entry_path.is_dir() {
                ("40000".to_string(), self.write_tree(&entry_path)?)
            } else {
                let content = fs::read(&entry_path)?;
                ("100644".to_string(), self.hash_object(&content, "blob")?)
            };
            
            entries.push((mode, name, hash));
        }
        
        entries.sort_by(|a, b| a.1.cmp(&b.1));
        
        let mut tree_data = Vec::new();
        for (mode, name, hash) in entries {
            write!(tree_data, "{} {}\0", mode, name)?;
            tree_data.extend_from_slice(&hex::decode(&hash).unwrap());
        }
        
        self.hash_object(&tree_data, "tree")
    }
}

fn main() -> std::io::Result<()> {
    let args: Vec<String> = std::env::args().collect();
    
    match args.get(1).map(|s| s.as_str()) {
        Some("init") => {
            Repository::init(Path::new("."))?;
            println!("Initialized empty repository");
        }
        Some("hash-object") => {
            let repo = Repository::open(Path::new(".")).expect("Not a repo");
            let content = fs::read(&args[2])?;
            let hash = repo.hash_object(&content, "blob")?;
            println!("{}", hash);
        }
        Some("cat-file") => {
            let repo = Repository::open(Path::new(".")).expect("Not a repo");
            let obj = repo.read_object(&args[2])?;
            println!("{:?}", obj);
        }
        _ => println!("Usage: git-rs <command>"),
    }
    
    Ok(())
}
```

## Key Concepts
- **SHA-1 hashing**: Content-addressable storage
- **Zlib compression**: Object storage
- **Tree structures**: Directories as objects
- **Object types**: Blob, Tree, Commit
