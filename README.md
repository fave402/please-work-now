# please-work-now

##  Explain Version Control

**Version control** is a system that records changes to a file or set of files over time, so that one can recall specific versions later, collaborate with others and manage code efficiently.

**Version control** allows you to revert selected files back to a previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a **Version control** also generally means that if you make mistakes or lose files, you can easily recover. 


---

##  Difference Between Git and GitHub

| Git | GitHub |
|----------|------------|
| Git is an open-source version control system used for managing and tracking changes in code. | GitHub is a code hosting platform for version control (like Git) and collaboration. |
| Tool that tracks code changes.  | Website that stores Git projects and allows collaboration. |
| Works locally on your computer. | Works as an online software. |
| Downloaded and Installed on your computer. | Accessed through a web browser by creating an account. |


---

##  List 3 Other GitHub Alternatives

Some GitHub alternatives include:

* GitLab
* Bitbucket
* Gitea


---

##  Difference Between Git Fetch and Git Pull

| Git Fetch | Git Pull |
|-------------|------------|
| Gets the latest changes from the remote repository. | Gets the latest changes and immediately applies (merges) them into your current branch. |
| Does not modify your local working files right away. | Updates your local working files immediately. |
| Safer because it lets you check the changes before merging. | Faster to use, but can sometimes lead to merge conflicts. | 

 
---

##  Explain Git Rebase

**Git rebase** moves or reapplies a series of commits made on one branch (for example, develop) onto the top of another branch (for example, master).


### Command for Git Rebase:

**git rebase** (--continue|--skip|--abort|--quit|--edit-todo|--show-current-patch).


---

##  Explain Git Cherry-pick

**Git Cherry-pick** allows you to copy a specific commit from one branch and apply it to another branch.


### Command for Git Cherry-pick:

**git cherry-pick** (--continue | --skip | --abort | --quit).