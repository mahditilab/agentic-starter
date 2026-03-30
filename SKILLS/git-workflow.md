# Git Workflow Skill

Provides structured git operations following best practices.

## Operations

### commit
Create a well-formatted commit with conventional commits format

Format: `[TYPE]: [description]`
Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`

**Usage**:
```
commit "feat: add user authentication"
commit "fix: resolve database connection issue"
```

### branch
Create a feature branch with proper naming

Format: `feature/[description]` or `fix/[description]`

**Usage**:
```
branch "feature/oauth2-integration"
```

### pullrequest
Create a pull request with proper description and metadata

**Usage**:
```
pullrequest "Add OAuth2 authentication"
```

### merge
Merge branches with automated checks

**Usage**:
```
merge feature/oauth2-integration --squash
```
