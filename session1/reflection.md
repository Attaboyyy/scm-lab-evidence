\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?



A commit history allows developers to track changes made to a project over time. For example, if a bug appears after a new change, developers can check previous commits to identify the cause. In my repository, I can refer to commit `c4e1bbf` to see when the `.gitignore` file was added. This makes software maintenance and troubleshooting easier.



\## Q2. Explain the difference between Git and GitHub.



Git is a version control tool used to manage and track changes on my local computer. GitHub is an online platform that hosts Git repositories and supports collaboration. I used Git to create commits and branches in my `scm-lab-evidence` repository. Meanwhile, I used GitHub to complete the `introduction-to-github` exercise and manage pull requests.



\## Q3. What risk does using a branch and pull request reduce?



Using a separate branch allows me to make changes without directly affecting the main branch. A pull request allows changes to be checked before they are merged. This reduces the risk of introducing errors or unwanted changes into the main project.



\## Q4. Which commands changed only your computer and which changed GitHub?



Commands such as `git init`, `git add`, `git commit`, `git switch`, `git merge` and `git restore` performed operations on my local computer. The `git push` command uploaded my local commits and updated the remote repository on GitHub. The `git clone` and `git pull` commands downloaded information from GitHub without changing the remote repository.



\## Git Concept Table



| Term | Definition |

|---|---|

| Repository | A place that stores project files and their version history. |

| Working tree | The folder containing files that I can view and edit. |

| Staging area | An area where changes are prepared before committing. |

| Commit | A saved snapshot of changes in a repository. |

| Branch | A separate line of development used to work on changes independently. |

| Merge | Combining changes from two branches. |

| Remote | A linked repository hosted elsewhere, such as on GitHub. |

| Push | Uploading local commits to a remote repository. |

| Pull | Downloading and integrating changes from a remote repository. |

| Clone | Creating a local copy of an existing repository. |



\## Method Used



I used the Git command line through Git Bash on Windows to perform the local repository operations.

