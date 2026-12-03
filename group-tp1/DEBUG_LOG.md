## Sargis Aghajanyan

### From Session 5

#### 1. Git: Not a git repository

- **What happened:** I ran `git status`, but Git showed `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I was in the wrong directory.
- **How I checked:** I looked at the path in Git Bash. I was in `UFAR_Debug_Task`, outside the repository folder.
- **The fix:** I ran `cd ~/Documents/UFAR_Debug_Task/devenir-etudiant`.
- **Did it work?** Yes. `git status` worked again.

#### 2. Git: Changes not staged for commit

- **What happened:** `git status` showed `Changes not staged for commit` for `group-tp1/DEBUG_LOG.md`.
- **My guess:** I had changed the file but had not staged it.
- **How I checked:** I ran `git status`.
- **The fix:** I ran `git add group-tp1/DEBUG_LOG.md` and then `git commit`.
- **Did it work?** Yes. The change was committed.

#### 3. Git: Nothing to commit

- **What happened:** I ran `git commit`, but Git showed `nothing to commit, working tree clean`.
- **My guess:** There were no new changes since my last commit.
- **How I checked:** I ran `git status` and `cat group-tp1/DEBUG_LOG.md`.
- **The fix:** No new commit was needed. I pushed the existing commits.
- **Did it work?** Yes. My branch was pushed to my fork.

#### 4. Git: Modify/delete merge conflict

- **What happened:** `git push` was rejected with `(fetch first)`. After I committed my changes and ran `git pull`, Git showed `CONFLICT (modify/delete)`.
- **My guess:** The file was deleted on GitHub while I had changed it on my computer.
- **How I checked:** I ran `git fetch fork` and `git log --oneline HEAD..fork/user-debug-log`. It showed `Delete group-tp1/DEBUG_LOG.md`.
- **The fix:** I kept my file with `git add group-tp1/DEBUG_LOG.md`, committed, and ran `git push`.
- **Did it work?** Yes. The push succeeded and the file is in my pull request.

#### 5. Python: SyntaxError

- **What happened:** Python showed a `SyntaxError` when I tried to run my code.
- **My guess:** I had forgotten a colon or made a typing mistake.
- **How I checked:** I checked the line mentioned in the error message.
- **The fix:** I corrected the syntax and added the missing colon.
- **Did it work?** Yes. The program ran successfully.

#### 6. Python: NameError

- **What happened:** Python showed a `NameError` because a variable was not defined.
- **My guess:** I had misspelled the variable name.
- **How I checked:** I checked the variable names in my code.
- **The fix:** I corrected the variable name.
- **Did it work?** Yes. The error disappeared.

#### 7. Python: TypeError

- **What happened:** Python showed a `TypeError` when I tried to combine a string and an integer.
- **My guess:** I was using incompatible data types.
- **How I checked:** I checked the types of the variables using `type()`.
- **The fix:** I converted the integer to a string using `str()`.
- **Did it work?** Yes. The operation worked correctly.

#### 8. Python: IndentationError

- **What happened:** Python showed an `IndentationError` when I ran my code.
- **My guess:** Some lines had incorrect indentation.
- **How I checked:** I checked the spaces and indentation inside the code block.
- **The fix:** I corrected the indentation and aligned the lines properly.
- **Did it work?** Yes. The program ran without indentation errors.

### From my own work

#### Copy command failed because of incorrect syntax

- **When and where:** While creating DEBUG_LOG.md in Git Bash.
- **What happened:** I accidentally typed the copy command twice without a space. Git Bash showed `cp: target 'DEBUG_LOG.md' is not a directory`.
- **My guess:** I had written the command incorrectly.
- **How I checked:** I looked at the command and noticed that it was duplicated.
- **The fix:** I ran `cp example.md DEBUG_LOG.md` correctly.
- **Did it work?** Yes. Both files appeared when I ran `ls`.