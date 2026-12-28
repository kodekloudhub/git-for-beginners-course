# Lab - Initialize a GIT Repository

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/ad29b041-30cc-412b-bf33-84f5ac5e1940)

<details>
<summary>1. What is the command to initialize a <code>git</code> repository?</summary>

```bash
git init
```

</details>

<details>
<summary>2. Initialize a git repository at <code>/home/sarah/story-blog</code>.</summary>

Create the directory first, as it doesn't exist yet.

```bash
mkdir -p /home/sarah/story-blog
cd /home/sarah/story-blog
git init
```

</details>

<details>
<summary>3. Which hidden folder gets created after initializing a git repository?</summary>

```bash
ls -a
```

The answer is `.git`.

</details>

<details>
<summary>4. Which area of a local Git repository contains files with active (uncommitted) changes immediately after initializing the repository?</summary>

`Working area`

</details>

<details>
<summary>5. Add a file to our project inside <code>/home/sarah/story-blog</code>.</summary>

```bash
echo "A Lion lay asleep in the forest" > lion-and-mouse.txt
```

</details>

<details>
<summary>6. In Git, which stage contains changes that are ready to be committed to the local repository?</summary>

`Staging area`

Don't run `git add` yet. You stage the file in a later question.

</details>

<details>
<summary>7. Information only</summary>

Run this command. You need its output for the next three questions.

```bash
git status
```

</details>

<details>
<summary>8. What commits are listed in the <code>git</code> repository?</summary>

`git status` shows `No commits yet`, so the answer is `No commits`.

</details>

<details>
<summary>9. What's the status of the <code>lion-and-mouse.txt</code> file in the repository?</summary>

`git status` lists it under `Untracked files`, so the answer is `Untracked`.

</details>

<details>
<summary>10. Which area of the local <code>git</code> repository is the <code>lion-and-mouse.txt</code> file in?</summary>

The file hasn't been staged, so it is in the `Working Area`.

</details>

<details>
<summary>11. Stage the file <code>lion-and-mouse.txt</code> to make it available for commit.</summary>

```bash
git add lion-and-mouse.txt
```

</details>

<details>
<summary>12. Set the Git username and email.</summary>

```bash
git config user.email sarah@example.com
git config user.name sarah
```

</details>

<details>
<summary>13. Make your first commit in this repository.</summary>

```bash
git status
git commit -m "Added the lion and mouse story"
```

</details>

<details>
<summary>14. What is the current status of the <code>notes.txt</code> file?</summary>

```bash
git status
```

The answer is `Untracked`.

</details>

<details>
<summary>15. Configure git to ignore this file permanently.</summary>

Add the name of the file to `.gitignore`:

```bash
echo "notes.txt" >> .gitignore
```

</details>

<details>
<summary>16. What's the status of the file <code>notes.txt</code> now in the <code>git status</code> command's output?</summary>

```bash
git status
```

The answer is `Not listed at all`.

</details>

<details>
<summary>17. Information only</summary>

The `.gitignore` file is itself untracked. It is good practice to track it with git.

</details>

<details>
<summary>18. Identify the state of the git repository at <code>/home/sarah/learning-app-ecommerce</code>. How many files are staged and how many are not?</summary>

```bash
cd /home/sarah/learning-app-ecommerce
git status
```

`README.md` is staged. `js/theme.js` is modified but not staged. The answer is `1 Staged and 1 Modified file`.

</details>

<details>
<summary>19. Make two separate commits in your repository.</summary>

`README.md` is already staged, so commit it first:

```bash
git commit -m "Add instructions for verification"
```

Then stage and commit `js/theme.js` in one step. The `-a` option stages all modified files that git already tracks.

```bash
git commit -am "Increase time from 400 to 500"
```

</details>

<details>
<summary>20. Check which files or folders the <code>/home/sarah/learning-app-ecommerce</code> repository is set to ignore in Git.</summary>

```bash
cat .gitignore
```

The answer is `.idea`.

</details>

<details>
<summary>21. Information only</summary>

`.idea/` holds personal settings for the IntelliJ IDEA IDE, so it shouldn't be checked in with the code.

</details>
