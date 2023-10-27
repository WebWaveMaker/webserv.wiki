# After Clone this Repository

execute below command

```
git config --local commit.template .gitmessage.txt
git config --local core.hooksPath .githooks/
```

1. **`git config --local commit.template .gitmessage.txt`**

    - Sets a commit message template (`.gitmessage.txt`) for this local repository, ensuring consistent commit message formatting.

2. **`git config --local core.hooksPath .githooks/`**

    - Configures Git to use custom hooks from the `.githooks` directory within this repository, allowing you to define and run specific pre-commit or post-commit actions.
