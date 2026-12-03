## Sargis

### From Session 5

#### 1. Git: Not a git repository

- **What happened:** I ran `git status`, but Git showed `fatal: not a git repository`.
- **My guess:** I was in the wrong directory.
- **How I checked:** I ran `pwd` and `ls` to check my current location.
- **The fix:** I used `cd` to enter the correct repository folder.
- **Did it work?** Yes. `git status` worked again.

#### 2. Git: Changes not staged for commit

- **What happened:** I tried to commit my changes, but Git did not include my modified file.
- **My guess:** I had forgotten to stage the changes.
- **How I checked:** I ran `git status`.
- **The fix:** I ran `git add filename`.
- **Did it work?** Yes. The file was staged successfully.

#### 3. Git: Nothing to commit

- **What happened:** Git showed `nothing to commit, working tree clean`.
- **My guess:** There were no new changes to save.
- **How I checked:** I ran `git status`.
- **The fix:** I made a change to a file, saved it, and staged it using `git add`.
- **Did it work?** Yes. Git detected the new changes.

#### 4. Git: Merge conflict

- **What happened:** Git showed a merge conflict when I tried to merge two branches.
- **My guess:** Both branches had changed the same part of a file.
- **How I checked:** I ran `git status` and opened the file with the conflict.
- **The fix:** I edited the file, resolved the conflict, and committed the result.
- **Did it work?** Yes. The merge conflict was resolved.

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