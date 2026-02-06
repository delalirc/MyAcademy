# 🔵 Project 13: Distributed Consensus (Raft)

## Overview
Implement the Raft consensus algorithm for distributed systems.

## Learning Objectives
- Raft algorithm
- Leader election
- Log replication
- Distributed state machines

## Requirements
1. Leader election
2. Log replication
3. Safety guarantees
4. Cluster membership

## Implementation

### Step 1: Core Types
```go
// internal/raft/types.go
package raft

type State int

const (
    Follower State = iota
    Candidate
    Leader
)

type LogEntry struct {
    Term    int
    Index   int
    Command interface{}
}

type Config struct {
    ID              string
    Peers           []string
    ElectionTimeout time.Duration
    HeartbeatPeriod time.Duration
}

// RPC messages
type RequestVoteArgs struct {
    Term         int
    CandidateID  string
    LastLogIndex int
    LastLogTerm  int
}

type RequestVoteReply struct {
    Term        int
    VoteGranted bool
}

type AppendEntriesArgs struct {
    Term         int
    LeaderID     string
    PrevLogIndex int
    PrevLogTerm  int
    Entries      []LogEntry
    LeaderCommit int
}

type AppendEntriesReply struct {
    Term    int
    Success bool
}
```

### Step 2: Raft Node
```go
// internal/raft/node.go
package raft

import (
    "math/rand"
    "sync"
    "time"
)

type Node struct {
    mu sync.Mutex
    
    // Persistent state
    id          string
    currentTerm int
    votedFor    string
    log         []LogEntry
    
    // Volatile state
    commitIndex int
    lastApplied int
    state       State
    
    // Leader state
    nextIndex  map[string]int
    matchIndex map[string]int
    
    // Channels
    applyCh     chan LogEntry
    heartbeatCh chan struct{}
    voteCh      chan struct{}
    
    peers  []string
    config Config
}

func NewNode(config Config) *Node {
    n := &Node{
        id:          config.ID,
        state:       Follower,
        peers:       config.Peers,
        config:      config,
        heartbeatCh: make(chan struct{}, 1),
        voteCh:      make(chan struct{}, 1),
        applyCh:     make(chan LogEntry, 100),
        nextIndex:   make(map[string]int),
        matchIndex:  make(map[string]int),
    }
    
    go n.run()
    return n
}

func (n *Node) run() {
    for {
        switch n.getState() {
        case Follower:
            n.runFollower()
        case Candidate:
            n.runCandidate()
        case Leader:
            n.runLeader()
        }
    }
}

func (n *Node) runFollower() {
    timeout := n.randomTimeout()
    
    select {
    case <-n.heartbeatCh:
        // Reset timeout
    case <-n.voteCh:
        // Reset timeout
    case <-time.After(timeout):
        n.setState(Candidate)
    }
}

func (n *Node) runCandidate() {
    n.mu.Lock()
    n.currentTerm++
    n.votedFor = n.id
    term := n.currentTerm
    n.mu.Unlock()
    
    votes := 1 // Vote for self
    voteCh := make(chan bool, len(n.peers))
    
    // Request votes from peers
    for _, peer := range n.peers {
        go func(peer string) {
            args := RequestVoteArgs{
                Term:         term,
                CandidateID:  n.id,
                LastLogIndex: n.lastLogIndex(),
                LastLogTerm:  n.lastLogTerm(),
            }
            
            reply := n.sendRequestVote(peer, args)
            voteCh <- reply.VoteGranted
        }(peer)
    }
    
    timeout := n.randomTimeout()
    
    for {
        select {
        case granted := <-voteCh:
            if granted {
                votes++
                if votes > (len(n.peers)+1)/2 {
                    n.setState(Leader)
                    return
                }
            }
        case <-n.heartbeatCh:
            n.setState(Follower)
            return
        case <-time.After(timeout):
            return // Start new election
        }
    }
}

func (n *Node) runLeader() {
    // Initialize leader state
    for _, peer := range n.peers {
        n.nextIndex[peer] = n.lastLogIndex() + 1
        n.matchIndex[peer] = 0
    }
    
    ticker := time.NewTicker(n.config.HeartbeatPeriod)
    defer ticker.Stop()
    
    for n.getState() == Leader {
        n.sendHeartbeats()
        <-ticker.C
    }
}

func (n *Node) sendHeartbeats() {
    for _, peer := range n.peers {
        go func(peer string) {
            n.mu.Lock()
            prevLogIndex := n.nextIndex[peer] - 1
            prevLogTerm := 0
            if prevLogIndex > 0 && prevLogIndex <= len(n.log) {
                prevLogTerm = n.log[prevLogIndex-1].Term
            }
            
            entries := n.log[n.nextIndex[peer]-1:]
            args := AppendEntriesArgs{
                Term:         n.currentTerm,
                LeaderID:     n.id,
                PrevLogIndex: prevLogIndex,
                PrevLogTerm:  prevLogTerm,
                Entries:      entries,
                LeaderCommit: n.commitIndex,
            }
            n.mu.Unlock()
            
            reply := n.sendAppendEntries(peer, args)
            
            n.mu.Lock()
            if reply.Success {
                n.nextIndex[peer] = prevLogIndex + len(entries) + 1
                n.matchIndex[peer] = n.nextIndex[peer] - 1
            } else if reply.Term > n.currentTerm {
                n.currentTerm = reply.Term
                n.state = Follower
            } else {
                n.nextIndex[peer]--
            }
            n.mu.Unlock()
        }(peer)
    }
}

func (n *Node) randomTimeout() time.Duration {
    return n.config.ElectionTimeout + 
           time.Duration(rand.Int63n(int64(n.config.ElectionTimeout)))
}
```

### Step 3: RPC Handlers
```go
// internal/raft/rpc.go
package raft

func (n *Node) RequestVote(args RequestVoteArgs, reply *RequestVoteReply) {
    n.mu.Lock()
    defer n.mu.Unlock()
    
    reply.Term = n.currentTerm
    reply.VoteGranted = false
    
    if args.Term < n.currentTerm {
        return
    }
    
    if args.Term > n.currentTerm {
        n.currentTerm = args.Term
        n.state = Follower
        n.votedFor = ""
    }
    
    // Check if candidate's log is up-to-date
    lastTerm := n.lastLogTerm()
    lastIndex := n.lastLogIndex()
    
    logOK := args.LastLogTerm > lastTerm ||
             (args.LastLogTerm == lastTerm && args.LastLogIndex >= lastIndex)
    
    if (n.votedFor == "" || n.votedFor == args.CandidateID) && logOK {
        n.votedFor = args.CandidateID
        reply.VoteGranted = true
        
        select {
        case n.voteCh <- struct{}{}:
        default:
        }
    }
}

func (n *Node) AppendEntries(args AppendEntriesArgs, reply *AppendEntriesReply) {
    n.mu.Lock()
    defer n.mu.Unlock()
    
    reply.Term = n.currentTerm
    reply.Success = false
    
    if args.Term < n.currentTerm {
        return
    }
    
    // Reset election timeout
    select {
    case n.heartbeatCh <- struct{}{}:
    default:
    }
    
    if args.Term > n.currentTerm {
        n.currentTerm = args.Term
        n.votedFor = ""
    }
    n.state = Follower
    
    // Check log consistency
    if args.PrevLogIndex > len(n.log) {
        return
    }
    
    if args.PrevLogIndex > 0 && n.log[args.PrevLogIndex-1].Term != args.PrevLogTerm {
        return
    }
    
    // Append entries
    for i, entry := range args.Entries {
        index := args.PrevLogIndex + i + 1
        if index <= len(n.log) {
            if n.log[index-1].Term != entry.Term {
                n.log = n.log[:index-1]
                n.log = append(n.log, entry)
            }
        } else {
            n.log = append(n.log, entry)
        }
    }
    
    // Update commit index
    if args.LeaderCommit > n.commitIndex {
        n.commitIndex = min(args.LeaderCommit, len(n.log))
    }
    
    reply.Success = true
}
```

## Key Concepts
- **Leader election**: Randomized timeouts prevent split votes
- **Log replication**: Leader sends entries to followers
- **Safety**: Only nodes with up-to-date logs can be leader
- **Commit**: Entry committed when replicated to majority
