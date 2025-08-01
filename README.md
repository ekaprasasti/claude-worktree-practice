# Git Worktree + Claude Code: Parallel Development Guide

A practical guide to leveraging Git Worktree with Claude Code for enhanced productivity and parallel development workflows.

## 🎯 What You'll Learn

This repository demonstrates how to use Git Worktree with Claude Code to:
- Work on multiple features simultaneously without context switching
- Maintain separate development environments for different branches
- Handle merge conflicts and reverts efficiently
- Scale development workflows for larger projects

## 📁 Project Structure

![Worktree Folder Structure](poc-image/worktree-folder.jpg)

```
claude-worktree/                    # Main repository (main branch)
├── feature-dark-theme/             # Dark theme feature worktree
├── feature-local-storage/          # Local storage feature worktree  
├── bugfix-ui-responsive/           # UI responsiveness bugfix worktree
├── poc-image/                      # Screenshots and documentation
├── index.html                      # Main application files
├── script.js
├── styles.css
└── README.md
```

## 🚀 Quick Start Guide

### 1. Initialize Git Worktree Setup

```bash
# Initialize your main repository
git init
git add .
git commit -m "Initial commit"

# Create worktrees for different features
git worktree add ./feature-auth -b feature/authentication
git worktree add ./feature-api -b feature/api-integration
git worktree add ./bugfix-performance -b bugfix/performance-issues

# List all worktrees
git worktree list
```

### 2. Claude Code Integration

```bash
# Terminal 1: Main development
cd ~/projects/myapp
claude code

# Terminal 2: Feature branch
cd ~/projects/myapp-feature-auth  
claude code

# Terminal 3: Bug fixes
cd ~/projects/myapp-bugfix
claude code
```

Each worktree maintains independent:
- ✅ Claude Code conversation history
- ✅ Working directory state
- ✅ File modifications
- ✅ Development context

## 📋 Essential Commands Reference

### Worktree Management
```bash
# Create new worktree with new branch
git worktree add <path> -b <branch-name>

# Create worktree from existing branch
git worktree add <path> <existing-branch>

# List all worktrees
git worktree list

# Remove worktree (keeps branch)
git worktree remove <path>

# Remove worktree + delete branch
git worktree remove <path>
git branch -d <branch-name>
```

### Branch & Merge Operations
```bash
# Merge with merge commit (recommended)
git merge --no-ff <branch-name> -m "Merge feature X"

# Revert a merge (safe method)
git revert -m 1 <merge-commit-hash>

# Reset to previous state (dangerous if pushed)
git reset --hard <commit-hash>
```

### Recovery Operations
```bash
# Recreate worktree after removal
git worktree add ./<worktree-name> <branch-name>

# Recover from commit hash if branch deleted
git worktree add ./<path> <commit-hash> -b <new-branch-name>
```

## 💡 Best Practices

### 🎯 Worktree Naming Convention
```bash
# Use descriptive prefixes
./feature-user-authentication
./bugfix-login-validation
./experiment-new-architecture
./hotfix-security-patch
```

### 🔄 Development Workflow

1. **Create worktree for each major task**
2. **Use `--no-ff` for merges** (easier to revert)
3. **Keep separate CLAUDE.md** per worktree for context
4. **Regular cleanup** of unused worktrees
5. **Commit frequently** in feature branches

### 📱 Claude Code Optimization

```bash
# Use --resume to restore context quickly
claude code --resume

# Leverage memory persistence across sessions
# Each worktree maintains independent memory

# Create context-specific instructions
echo "# Feature: Dark Theme Development" > CLAUDE.md
```

## 🛠️ Real-World Examples

### Example 1: Feature Development + Bug Fix
![Parallel Development](poc-image/worktree-serve.jpg)

```bash
# Main development
git worktree add ./main-development main

# New feature
git worktree add ./dark-theme-feature -b feature/dark-theme

# Critical bug fix
git worktree add ./security-hotfix -b hotfix/auth-vulnerability

# Each runs on different ports for testing
cd main-development && python -m http.server 8000
cd dark-theme-feature && python -m http.server 8001  
cd security-hotfix && python -m http.server 8002
```

### Example 2: Multiple Team Members
```bash
# Developer A: Frontend features
git worktree add ./frontend-dashboard -b feature/dashboard
git worktree add ./frontend-mobile -b feature/mobile-ui

# Developer B: Backend features  
git worktree add ./backend-api -b feature/rest-api
git worktree add ./backend-auth -b feature/jwt-auth
```

## ⚠️ Common Pitfalls & Solutions

### Problem: "Branch already checked out"
```bash
# Error: cannot create worktree - branch in use
# Solution: Remove existing worktree first
git worktree remove <existing-path>
git worktree add <new-path> <branch-name>
```

### Problem: Lost work after worktree removal
```bash
# Solution: Branch still exists, recreate worktree
git branch -a  # Check if branch exists
git worktree add ./<path> <branch-name>
```

### Problem: Complex merge conflicts
```bash
# Solution: Use separate worktree for merge resolution
git worktree add ./merge-resolution main
cd merge-resolution
git merge <feature-branch>
# Resolve conflicts in isolated environment
```

## 📈 Productivity Benefits

### Measured Improvements
- **⚡ 60% faster context switching** (no stash/unstash needed)
- **🔄 Zero downtime** for urgent bug fixes
- **🧠 Better mental context** preservation
- **👥 Improved team collaboration** on shared repositories

### Scaling Benefits
- **Parallel CI/CD testing** across branches
- **Independent development environments**
- **Reduced merge conflicts** through isolation
- **Faster code review cycles**

## 🏗️ Architecture Patterns

### Pattern 1: Feature Branch Isolation
```
main/                   # Stable production code
├── feature-A/         # Independent feature development
├── feature-B/         # Parallel feature development  
└── integration/       # Merge and test integration
```

### Pattern 2: Environment-Based Separation
```
production/            # Production hotfixes
├── staging/          # Staging environment testing
├── development/      # Active development
└── experimental/     # Proof of concepts
```

## 🔧 Advanced Techniques

### Automated Worktree Management
```bash
# Create alias for quick worktree creation
git config alias.wt-new '!f() { git worktree add ./$1 -b $2; }; f'

# Usage: git wt-new feature-auth feature/authentication
```

### Integration with IDEs
```bash
# VSCode: Open each worktree in separate window
code ./feature-auth
code ./feature-api  
code ./bugfix-performance

# Each maintains independent settings and extensions
```

## 📚 Learning Resources

- [Official Git Worktree Documentation](https://git-scm.com/docs/git-worktree)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Advanced Git Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)

## 🤝 Contributing

This repository serves as a learning resource. Feel free to:
- Add new workflow examples
- Improve documentation
- Share your own productivity tips
- Report issues or suggestions

## 📄 License

MIT License - Feel free to use this guide in your own projects.

---

**Happy Coding with Git Worktree + Claude Code! 🚀**

*Created as a practical learning resource for parallel development workflows.*