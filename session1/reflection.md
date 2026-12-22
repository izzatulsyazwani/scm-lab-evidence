\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?

Each commit records what changed, who changed it and when. If a bug appears later, I can read the history to find the commit that introduced it and undo only that change. In my own repository, I added .gitignore in its own commit, so if it ever caused a problem I could revert just that one commit without touching my README.



\## Q2. Difference between Git and GitHub

Git is the program on my computer that keeps the history of my files. GitHub is a website that hosts Git repositories and adds features such as pull requests. My exercise repository, skills-introduction-to-github, was created on GitHub and I worked on it in the browser. My repository scm-lab-evidence started on my computer with Git, and GitHub only had it after I ran git push.



\## Q3. What risk does a branch and pull request reduce?

In the exercise I worked on the branch my-first-branch and merged it with pull request #2. My change stayed off main until I merged it, so a mistake could not break the working version. A pull request also gives other people a chance to review the change before it is merged.



\## Q4. Which commands changed only my computer, and which changed GitHub?

git config, init, add, commit, diff, status, switch, merge, branch -d, restore and remote add changed only my computer. git push was the command that changed GitHub. git clone and git pull only downloaded from GitHub and did not change it.



\## Concept table

| Term | Definition |

|---|---|

| Repository | A project folder together with the full record of every change made to it. |

| Working tree | The actual files and folders I see and edit on my computer right now. |

| Staging area (index) | A holding area where I place the changes I want in my next commit. |

| Commit | A saved snapshot of the staged changes, stored with a message, the author and the date. |

| Branch | A movable label pointing at a line of commits, so I can work on something without touching main. |

| Merge | Joining the work from one branch into another. |

| Remote | A copy of the repository kept on another server, such as origin on GitHub. |

| Push / Pull / Clone | Push sends my commits to the remote. Pull brings new commits from the remote into my copy. Clone makes a first full copy of a remote repository on my computer. |

