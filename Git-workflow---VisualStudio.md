# Git workflow - VisualStudio
## 0. Prerequisites
<details><summary>Git -> Clone Repository...</summary>

![Git -> Clone Repository](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/0a_marked.png?raw=true)

Fill remote 'Repository location' and your local 'Path'<br>
![Fill remote 'Repository location' and your local 'Path'](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/0b_marked.png?raw=true)
</details>
<details><summary>Git -> Settings</summary>

![Git -> Settings](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/0c_marked.png?raw=true)

Rebase local branch when pulling = True<br>
![Rebase local branch when pulling = True](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/0d_marked.png?raw=true)
</details>

## 1. Create branch for a new feature
<details><summary>Git -> Manage Branches</summary>

![Git -> Manage Branches](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/1a_marked.png?raw=true)
</details>

<details><summary>master -> New Local Branch From...</summary>

![master -> New Local Branch From...](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/1b_marked.png?raw=true)
</details>

<details><summary>Branch name: feature/feature-name</summary>

![Branch name: feature/feature-name](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/1c.png?raw=true)
</details>

## 2. Code/Do_your_stuff -> commit
<details><summary>Git -> Commit or Stash...</summary>

![Git -> Commit or Stash...](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/2a_marked.png?raw=true)

Select files and add commit message<br>
![Select files and add commit message](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/2b_marked.png?raw=true)
</details>

## 3. (Frequently) Check for new changes on the remote repository
<details><summary>Pull changes from remote</summary>

master -> Checkout<br>
![master -> Checkout](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3a_marked.png?raw=true)

master -> Pull<br>
![master -> Pull](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3b_marked.png?raw=true)

feature/feature-name -> Checkout<br>
![feature/feature-name -> Checkout](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3e_marked.png?raw=true)

master -> Rebase 'feature/feature-name' onto 'master'<br>
![master -> Rebase 'feature/feature-name' onto 'master'](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3f_marked.png?raw=true)
</details>

<details><summary>No conflicts</summary>

Case 1 - Already up to date<br>
![Already up to date](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3c.png?raw=true)

Case 2 - Downloading changes without conflicts<br>
![Downloading changes - master](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3d.png?raw=true)

![Downloading changes - feature/feature-name](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3g.png?raw=true)
</details>
<details><summary>Conflicts</summary>

![Conflict](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3h.png?raw=true)

<details><summary>[C] Conflict</summary>

![C like Conflict](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3i.png?raw=true)
</details>

<details><summary>Resolve conflicts in VisualStudio</summary>

![Resolve conflicts in VisualStudio - before](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3j.png?raw=true)

![Resolve conflicts in VisualStudio - after](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3k.png?raw=true)
</details>

<details><summary>Rebase - Continue</summary>

![Rebase - continue](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3l.png?raw=true)

![Rebase - success](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/3m.png?raw=true)
</details>
</details>

## 4. When feature is finished -> squash
<details><summary>Git -> Manage Branches</summary>

![git status - 3 commits](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/4a.png?raw=true)
</details>

<details><summary>Select commits -> Squash Commits...</summary>

![Select commits -> Squash Commits...](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/4c_marked.png?raw=true)

Commit message before editing<br>
![Commit message before editing](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/4d.png?raw=true)

Changed commit message<br>
![Changed commit message](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/4e.png?raw=true)

![Squashed commits](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/4f.png?raw=true)
</details>

## 5. When feature is finished -> push
<details><summary>Git -> Push</summary>

![feature/feature-name -> Push](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/5a_marked.png?raw=true)

![Git -> Push - success](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/5b.png?raw=true)
</details>

## 6. Pull request
Create a pull request in accordance with the guidelines on:
[Branching policy](https://github.com/intive/patronage21-qa/wiki/Branching-policy)
<details><summary>Select the appropriate base branch</summary>

![Create Pull Request](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/6a_marked.png?raw=true)

![Correct branches](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/6b_marked.png?raw=true)
</details>

## 7. Merge
When your pull request is approved by the appropriate number of people, do the merge according to the guidelines on:
[Branching policy](https://github.com/intive/patronage21-qa/wiki/Branching-policy)

## 8. Delete useless branch
<details><summary>Remote branch</summary>

![Delete branch after merge](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8a.png?raw=true)

OR

![Standard way to delete remote branch step1](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8b_marked.png?raw=true)

![Standard way to delete remote branch step2](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8c_marked.png?raw=true)
</details>
<details><summary>Local branch</summary>

<details><summary>master -> Checkout</summary>

![master -> Checkout](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8d_marked.png?raw=true)
</details>
<details><summary>master -> Pull</summary>

![master -> Pull](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8e_marked.png?raw=true)

![master -> Pull - success](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8f.png?raw=true)
</details>
<details><summary>feature/feature-name -> Delete</summary>

![feature/feature-name -> Delete](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8g_marked.png?raw=true)

![feature/feature-name -> Delete](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/VisualStudio/8h.png?raw=true)
</details>
</details>