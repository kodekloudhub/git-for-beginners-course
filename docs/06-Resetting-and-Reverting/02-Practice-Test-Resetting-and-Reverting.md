# Lab - Resetting and Reverting

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/97872df7-b164-4b05-8a51-3c35fcc217f4)

<details>
<summary>1. Information only</summary>

Run every command in this lab inside the story repository:

```bash
cd /home/sarah/story-blog
```

</details>

<details>
<summary>2. Check the previous commit and identify the number of stories Sarah modified.</summary>

```bash
git log -n 1 --name-only
```

The answer is `5`.

</details>

<details>
<summary>3. Undo all the changes made in the previous commit. The changes must be retained in the commit history.</summary>

`git revert` makes a new commit that undoes an earlier one, so the history is kept.

```bash
git revert HEAD
```

Git opens the `vi` editor with a default commit message. Type `:wq` and press `Enter` to accept it.

</details>

<details>
<summary>4. Which flag of the <code>git reset</code> command can be used to retain changes that were made on target commit after the reset operation?</summary>

`--soft`

</details>

<details>
<summary>5. Which flag of the <code>git reset</code> command can be used to drop changes that were made on target commit after the reset operation?</summary>

`--hard`

</details>

<details>
<summary>6. Undo the last commit so that it is no longer part of the GIT history, while keeping the unfinished changes.</summary>

```bash
git reset --soft HEAD~1
```

Run `git status` to check that `hare-and-tortoise.txt` is still staged.

</details>

<details>
<summary>7. Sarah has now completed her story. Commit the current version of the story.</summary>

```bash
git commit -am "Finish hare-and-tortoise story"
```

</details>

<details>
<summary>8. Check the logs and count the number of commits Sarah has made since she previously finished her story.</summary>

```bash
git log --oneline
```

Count the commits above `Finish hare-and-tortoise story`. The answer is `3`.

</details>

<details>
<summary>9. Remove all commits and changes made since the commit <code>Finish hare-and-tortoise story</code>.</summary>

There are 3 commits to remove:

```bash
git reset --hard HEAD~3
```

</details>
