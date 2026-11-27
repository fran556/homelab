
# Lab Journal

## 2026-11-27 — Session 01: Homelab Project initialization

### Objective
What do I want to accomplish today? <br>
Create the initial structure for my Homelab project and establish a documentation workflow using Markdown and Git.

### Research
What did I read or investigate?
- Reviewed how Markdown works.
- Learned the difference between Git and GitHub.
- Explored how Git tracks changes in files.
- Used some Git commands.

### Work performed
What did I actually do?
- Created the homelab project directory.
- Created the initial Markdown files.
- Initialized a local Git repository.

### Commands used
Initialize Git:
```bash
git init
```

Add the files to the staging area:
```bash
git add README.md or path from the files
```

Save changes permanently to the local repository:
```bash
git commit -m "docs: create homelab project structure"
```
Check repository status:
```bash
git status
```
Synchronize(push) a local repository with the remote repository on GitHub
```bash
git remote add origin https://github.com/fran556/homelab.git
git branch -M main
git push -u origin main
```
Change URL of the remote repository:<br>
Verify the URL:
```bash
git remote -v
```
Change URL:

```bash
git remote set-url origin https://github.com/USUARIO-CORRECTO/homelab.git
```


### Results
What worked?
- The initial project structure was created successfully. The repository is ready to track documentaion.
- The remote repository on GitHub.

### Problems
What errors or difficulties did I encounter?<br>
- Push failed.
- Authentication failed: invalid credentials(wrong username).

### What I learned
What new knowledge did I gain?
- Markdown is a lightweight format for writing documentation.
- The staging area is where we prepare the files to be committed.
- A commit is when a file is permanently saved in your local repository.
- Fix the authentication problems and change the URL of the remote repository.

### Next steps
What should I do in the next session?
- Homelab learning roadmap.

### References
- [Markdown Syntax](https://www.markdownguide.org/basic-syntax/#overview)
- [Git](https://git-scm.com/book/en/v2)
