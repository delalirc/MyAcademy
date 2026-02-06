# 🔵 Project 12: Container Runtime

## Overview
Build a minimal container runtime using Linux namespaces and cgroups.

## Learning Objectives
- Linux namespaces
- Cgroups for resource limiting
- Syscalls in Go
- Container isolation

## Requirements
1. Process isolation (PID namespace)
2. Filesystem isolation (mount namespace)
3. Resource limits (cgroups)
4. Network namespace (basic)

**Note**: Requires Linux and root privileges.

## Implementation

### Step 1: Container Config
```go
// internal/container/config.go
package container

type Config struct {
    Command    []string
    Hostname   string
    RootFS     string
    MemoryMB   int
    CPUPercent int
}

type Container struct {
    ID     string
    Config Config
    PID    int
}
```

### Step 2: Namespace Creation
```go
// internal/container/namespace.go
package container

import (
    "os"
    "os/exec"
    "syscall"
)

func (c *Container) Run() error {
    // Create command with new namespaces
    cmd := exec.Command("/proc/self/exe", append([]string{"child"}, c.Config.Command...)...)
    
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr
    
    cmd.SysProcAttr = &syscall.SysProcAttr{
        Cloneflags: syscall.CLONE_NEWUTS |    // Hostname
                    syscall.CLONE_NEWPID |    // PID
                    syscall.CLONE_NEWNS |     // Mount
                    syscall.CLONE_NEWNET |    // Network
                    syscall.CLONE_NEWIPC,     // IPC
        Unshareflags: syscall.CLONE_NEWNS,
    }
    
    // Set hostname via env (will be read by child)
    cmd.Env = append(os.Environ(), "CONTAINER_HOSTNAME="+c.Config.Hostname)
    
    if err := cmd.Start(); err != nil {
        return err
    }
    
    c.PID = cmd.Process.Pid
    
    // Setup cgroups
    if err := c.setupCgroups(); err != nil {
        cmd.Process.Kill()
        return err
    }
    
    return cmd.Wait()
}

// Called inside the new namespace
func RunChild(args []string) error {
    // Set hostname
    hostname := os.Getenv("CONTAINER_HOSTNAME")
    if hostname != "" {
        syscall.Sethostname([]byte(hostname))
    }
    
    // Setup root filesystem
    if err := setupRootFS(); err != nil {
        return err
    }
    
    // Execute command
    cmd := exec.Command(args[0], args[1:]...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr
    
    return cmd.Run()
}
```

### Step 3: Root Filesystem
```go
// internal/container/rootfs.go
package container

import (
    "os"
    "path/filepath"
    "syscall"
)

func setupRootFS() error {
    rootfs := os.Getenv("CONTAINER_ROOTFS")
    if rootfs == "" {
        rootfs = "/tmp/container-root"
    }
    
    // Mount proc
    procPath := filepath.Join(rootfs, "proc")
    os.MkdirAll(procPath, 0755)
    if err := syscall.Mount("proc", procPath, "proc", 0, ""); err != nil {
        return err
    }
    
    // Pivot root
    if err := pivotRoot(rootfs); err != nil {
        return err
    }
    
    return nil
}

func pivotRoot(newroot string) error {
    // Bind mount newroot to itself
    if err := syscall.Mount(newroot, newroot, "", syscall.MS_BIND|syscall.MS_REC, ""); err != nil {
        return err
    }
    
    // Create old_root directory
    oldroot := filepath.Join(newroot, ".old_root")
    os.MkdirAll(oldroot, 0700)
    
    // Pivot root
    if err := syscall.PivotRoot(newroot, oldroot); err != nil {
        return err
    }
    
    // Change to new root
    if err := os.Chdir("/"); err != nil {
        return err
    }
    
    // Unmount old root
    oldroot = "/.old_root"
    if err := syscall.Unmount(oldroot, syscall.MNT_DETACH); err != nil {
        return err
    }
    
    return os.RemoveAll(oldroot)
}
```

### Step 4: Cgroups
```go
// internal/container/cgroups.go
package container

import (
    "fmt"
    "os"
    "path/filepath"
    "strconv"
)

const cgroupRoot = "/sys/fs/cgroup"

func (c *Container) setupCgroups() error {
    // Memory limit
    if c.Config.MemoryMB > 0 {
        memPath := filepath.Join(cgroupRoot, "memory", "container-"+c.ID)
        os.MkdirAll(memPath, 0755)
        
        // Set limit
        limitBytes := int64(c.Config.MemoryMB) * 1024 * 1024
        writeFile(filepath.Join(memPath, "memory.limit_in_bytes"), strconv.FormatInt(limitBytes, 10))
        
        // Add process to cgroup
        writeFile(filepath.Join(memPath, "cgroup.procs"), strconv.Itoa(c.PID))
    }
    
    // CPU limit
    if c.Config.CPUPercent > 0 {
        cpuPath := filepath.Join(cgroupRoot, "cpu", "container-"+c.ID)
        os.MkdirAll(cpuPath, 0755)
        
        // 100000 is the default period
        quota := int64(c.Config.CPUPercent) * 1000
        writeFile(filepath.Join(cpuPath, "cpu.cfs_quota_us"), strconv.FormatInt(quota, 10))
        writeFile(filepath.Join(cpuPath, "cpu.cfs_period_us"), "100000")
        
        // Add process
        writeFile(filepath.Join(cpuPath, "cgroup.procs"), strconv.Itoa(c.PID))
    }
    
    return nil
}

func (c *Container) cleanupCgroups() {
    os.RemoveAll(filepath.Join(cgroupRoot, "memory", "container-"+c.ID))
    os.RemoveAll(filepath.Join(cgroupRoot, "cpu", "container-"+c.ID))
}

func writeFile(path, content string) error {
    return os.WriteFile(path, []byte(content), 0644)
}
```

### Step 5: Main
```go
// main.go
package main

import (
    "fmt"
    "os"
    
    "github.com/yourusername/minicontainer/internal/container"
)

func main() {
    if len(os.Args) < 2 {
        fmt.Println("Usage: minicontainer run <command>")
        os.Exit(1)
    }
    
    switch os.Args[1] {
    case "run":
        c := &container.Container{
            ID: fmt.Sprintf("%d", os.Getpid()),
            Config: container.Config{
                Command:    os.Args[2:],
                Hostname:   "container",
                RootFS:     "/tmp/alpine-root",
                MemoryMB:   100,
                CPUPercent: 50,
            },
        }
        
        if err := c.Run(); err != nil {
            fmt.Println("Error:", err)
            os.Exit(1)
        }
        
    case "child":
        if err := container.RunChild(os.Args[2:]); err != nil {
            fmt.Println("Error:", err)
            os.Exit(1)
        }
    }
}
```

## Usage
```bash
# Download Alpine rootfs
mkdir -p /tmp/alpine-root
curl -o alpine.tar.gz https://dl-cdn.alpinelinux.org/alpine/v3.18/releases/x86_64/alpine-minirootfs-3.18.0-x86_64.tar.gz
tar -xzf alpine.tar.gz -C /tmp/alpine-root

# Run container (requires root)
sudo go run . run /bin/sh
```

## Key Concepts
- **Namespaces**: `CLONE_NEWPID`, `CLONE_NEWUTS`, `CLONE_NEWNS`
- **Cgroups**: Resource limits via filesystem
- **pivot_root**: Change root filesystem
- **Syscalls**: Direct Linux kernel interaction
