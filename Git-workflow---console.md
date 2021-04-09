# Git workflow - console
## 0. Prerequisites
<details><summary>git clone https://github.com/intive/patronage21-qa.git</summary></details>
<details><summary>cd patronage21-qa</summary></details>

## 1. Create branch for a new feature
<details><summary>git checkout master</summary>

![git checkout master](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/1a.png?raw=true)
</details>
<details><summary>git checkout -b feature/feature-name</summary>

![git checkout -b feature/feature-name](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/1b.png?raw=true)
</details>
<details><summary>git branch -u origin/master</summary>

![git branch -u origin/master](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/1c.png?raw=true)
</details>

## 2. Code/Do_your_stuff -> commit
Display the state of the working directory and the staging area
<details><summary>git status</summary>

![git status](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/2a.png?raw=true)
</details>

Stage specific file
<details><summary>git add path_to_file/filename.extension</summary>

![git add path_to_file/filename.extension](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/2b.png?raw=true)
</details>

OR

Stage all files (new, modified, deleted)
<details><summary>git add -A</summary>

![git add -A](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/2c.png?raw=true)
</details>
<details><summary>git commit -m "feature Commit message"</summary>

![git commit -m "feature Commit message"](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/2d.png?raw=true)
</details>

## 3. (Frequently) Check for new changes on the remote repository

<details><summary>git pull --rebase   (No conflicts)</summary>

Case 1 - Already up to date<br>
![Already up to date](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3a_marked.png?raw=true)

Case 2 - Downloading changes without conflicts<br>
![Downloading changes](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3b_marked.png?raw=true)
</details>
<details><summary>git pull --rebase   (Conflicts)</summary>

![Rebase conflict](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3c_marked.png?raw=true)
<details><summary>Resolve conflicts in text editor</summary>

Before<br>
![Conflict in text editor - before](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3d.png?raw=true)

After<br>
![Conflict in text editor - after](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3e.png?raw=true)
</details>

OR

<details><summary>Resolve conflicts in VisualStudio</summary>

![Conflict in visual studio - before](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3f.png?raw=true)

![Conflict in visual studio - after](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3g_marked.png?raw=true)
</details>
<details><summary>git add path_to_file/filename.extension</summary>

![git add path_to_file/filename.extension](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3h.png?raw=true)
</details>
<details><summary>git rebase --continue</summary>

![git rebase --continue](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/3i_marked.png?raw=true)
</details>
</details>

## 4. When feature is finished -> squash
<details><summary>git rebase -i</summary>

![git status - 3 commits](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4a.png?raw=true)

![interactive rebase](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4b.png?raw=true)

Commits before editing
![pick](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4c_marked.png?raw=true)

Squash commits
![squash](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4d_marked.png?raw=true)

Commit message before editing
![commit messages - before](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4e_marked.png?raw=true)

Changed commit message
![commit messages - after](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4f_marked.png?raw=true)

![squashed commits](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/4g_marked.png?raw=true)
</details>

## 5. When feature is finished -> push
<details><summary>git push origin HEAD</summary>

_**WARNING:**_ If you have to use _--force_
<br>use: `git push origin HEAD --force-with-lease`

![git push origin HEAD](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/5.png?raw=true)
</details>

## 6. Pull request
Create a pull request in accordance with the guidelines on:
[Branching policy](https://github.com/intive/patronage21-qa/wiki/Branching-policy)
<details><summary>Select the appropriate base branch</summary>

![Create Pull Request](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/6a_marked.png?raw=true)

![Correct branches](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/6b_marked.png?raw=true)
</details>

## 7. Merge
When your pull request is approved by the appropriate number of people, do the merge according to the guidelines on:
[Branching policy](https://github.com/intive/patronage21-qa/wiki/Branching-policy)

## 8. Delete useless branch
<details><summary>Remote branch</summary>

![Delete branch after merge](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8a.png?raw=true)

OR

![Standard way to delete remote branch step1](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8b_marked.png?raw=true)

![Standard way to delete remote branch step2](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8c_marked.png?raw=true)
</details>
<details><summary>Local branch</summary>

<details><summary>git checkout master</summary>

![git checkout master](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8d.png?raw=true)
</details>
<details><summary>git pull --rebase</summary>

![git pull --rebase](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8e.png?raw=true)
</details>
<details><summary>git branch -D feature/feature-name</summary>

![git branch -D feature/feature-name](https://github.com/WysockiPatryk/GitFlowExample/blob/master/img/Console/8f.png?raw=true)
</details>
</details>
