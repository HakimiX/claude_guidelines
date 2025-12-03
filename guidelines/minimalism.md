# Minimalism Guidelines

This document defines rules for keeping code changes focused and minimal.

## Core Principle

Every code change should be the smallest possible change that accomplishes the task. Unrelated modifications introduce risk, complicate reviews, and obscure intent.


## Change Scope Rules

### Only Touch What's Necessary

- Modify only files directly related to the current task
- Do not fix unrelated issues discovered while working
- Do not improve code style in files you're editing for other reasons
- If you notice something worth fixing, mention it separately

### No Drive-By Refactoring

- Never refactor "while you're in there"
- Do not rename variables for clarity unless that's the task
- Do not reorganize imports or code structure opportunistically
- Do not convert between equivalent patterns (e.g., for loop to list comprehension)

### Documentation Changes

- Do not add docstrings to functions you didn't create or modify
- Do not add type hints to unchanged code
- Do not add inline comments explaining existing logic
- Only document what you're actively changing


## Deletion Rules

When removing code:

- Delete completely with no trace
- No `# removed` or `# deprecated` comments
- No keeping old code in comments "for reference"
- No renaming unused parameters to `_param`
- If something is unused, it should not exist

```python
# Wrong - leaving traces
# def old_function():  # REMOVED
#     pass

_unused_param = None  # kept for backwards compatibility

# Correct - clean deletion
# (the code simply doesn't exist)
```


## What Not To Add

Unless explicitly requested, do not add:

- Logging statements
- Error handling for edge cases that don't exist
- Configuration options for hardcoded values
- Abstract base classes for single implementations
- Factory functions for simple object creation
- Utility functions for one-time operations
- Constants for values used once
- Type aliases that don't improve clarity


## Feature Flags and Backwards Compatibility

- Do not add feature flags for new code
- Do not maintain backwards compatibility for internal code
- Do not create migration paths for breaking changes in development
- If changing an interface, change all call sites at once


## The Right Amount of Code

- Three similar lines is better than a premature abstraction
- A repeated pattern twice is not enough to justify a helper
- Inline code is often clearer than a well-named function
- The goal is working software, not elegant architecture


## AI Instructions

When generating or modifying code:

- Before making any change, ask: "Is this necessary for the task?"
- Resist the urge to "clean up" surrounding code
- Do not suggest improvements to code that works
- If asked to fix a bug, fix only that bug
- If asked to add a feature, add only that feature
- Changes should be reviewable in under 5 minutes when possible
