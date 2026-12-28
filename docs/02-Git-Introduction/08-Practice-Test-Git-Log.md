# Lab - GIT Log

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/761f6611-e603-492d-8553-57c78053a50d)

<details>
<summary>1. Check the <code>git log</code> command output in <code>/home/sarah/story-blog</code>.</summary>

```bash
cd /home/sarah/story-blog
git log
```

There are no commits yet, so git reports `fatal: your current branch 'master' does not have any commits yet`.

</details>

<details>
<summary>2. Sarah has written a story <code>lion-and-mouse.txt</code>. Commit it to the local <code>git</code> repo.</summary>

```bash
git add lion-and-mouse.txt
git commit -m "Added the lion and mouse story"
```

</details>

<details>
<summary>3. Check the <code>git log</code> command output again.</summary>

```bash
git log
```

You need this output for the next question.

</details>

<details>
<summary>4. Which info is not displayed in <code>git log</code>?</summary>

`List of changed files`

</details>

<details>
<summary>5. List the changed files as well.</summary>

```bash
git log --name-only
```

</details>

<details>
<summary>6. Which branch has the changes been committed to?</summary>

The first line of the `git log` output shows `(HEAD -> master)`, so the answer is `master`.

</details>

<details>
<summary>7. Who is the <b>Author</b> of the commit in the git repo?</summary>

The `Author` line of the `git log` output shows `sarah`.

</details>

<details>
<summary>8. Another user has committed a new file to the repository now. Identify the user and the new file that was added.</summary>

```bash
git log --name-only
```

Find the commit with the message `Added a new story`. The answer is `Tom added frogs-and-ox.txt`.

</details>

<details>
<summary>9. What is the option for the <code>git log</code> command to display the logs in a compact way (one log per line)?</summary>

```bash
git log --oneline
```

The answer is `--oneline`.

</details>

<details>
<summary>10. Explore the repository at <code>/home/sarah/learning-app-ecommerce</code>.</summary>

```bash
cd /home/sarah/learning-app-ecommerce
ls
git status
git log
```

If the log fills the screen, press `q` to leave it.

</details>

<details>
<summary>11. List the last 3 commits alone.</summary>

```bash
git log -n 3
```

</details>

<details>
<summary>12. Identify who made the latest commit in the new repository.</summary>

```bash
git log -n 1
```

The answer is `Tej`.

</details>

<details>
<summary>13. Judging by their actions, can you guess who may be the javascript developer in the team?</summary>

Show only the commits that changed `js/theme.js`:

```bash
git log --name-only -- js/theme.js
```

The newest commit in the list is by `Max`.

</details>
