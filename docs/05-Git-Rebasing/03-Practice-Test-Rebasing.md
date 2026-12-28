# Lab - Rebasing

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/a6f9b38c-d180-4e22-aabc-786d19f78672/lesson/8ebeda6d-a4ba-4269-b0ff-130327adf46c)

<details>
<summary>1. Explore the local repository at <code>/home/sarah/story-blog</code>.</summary>

```bash
cd /home/sarah/story-blog
git status
git log --oneline
```

</details>

<details>
<summary>2. Check the UI of the remote repository and identify who pushed the last commit.</summary>

1. Click `Gitea Portal UI` at the top of the terminal and sign in with the credentials given in the question.
1. Open the `sarah/story-blog` repository.
1. Click `Commits`. The latest commit is at the top of the list.

The answer is `Tom`.

</details>

<details>
<summary>3. Checkout the master branch and pull changes from remote.</summary>

```bash
git checkout master
git pull origin master
```

Git opens the `vi` editor with a default commit message. Type `:wq` and press `Enter` to accept it.

</details>

<details>
<summary>4. Information only</summary>

Sarah wants the latest `story-index.txt` in her working branch, without a merge conflict.

</details>

<details>
<summary>5. Check out the <code>story/hare-and-tortoise</code> branch. How many commits do you see in the current branch?</summary>

```bash
git checkout story/hare-and-tortoise
git log --oneline
```

The answer is `5`.

</details>

<details>
<summary>6. Rebase the <code>story/hare-and-tortoise</code> branch on top of <code>master</code>.</summary>

```bash
git checkout story/hare-and-tortoise
git rebase master
```

</details>

<details>
<summary>7. Check the stories and the index file now.</summary>

```bash
ls
cat story-index.txt
git log
```

The log now includes the commits from the other users.

</details>

<details>
<summary>8. Check the new commits on <code>story/hare-and-tortoise</code>.</summary>

```bash
git log --oneline
```

</details>

<details>
<summary>9. Squash the last 3 commits into a single commit.</summary>

```bash
git rebase -i HEAD~3
```

Git opens the `vi` editor twice.

The first time, it shows the list of commits. Press `i` to edit. Leave the first line as it is, and change `pick` to `squash` on the second and third lines:

```
pick 1c31a9b Add first draft of hare-and-tortoise story
squash 3fcd66a Update hare-and-tortoise
squash 2ab6b90 Finish hare-and-tortoise
```

Your hashes will be different. Press `Esc`, type `:wq` and press `Enter`.

The second time, it shows the three old commit messages. Delete them by pressing `dd` on each line. Then press `i` and type the new message:

```
Add hare-and-tortoise story
```

Press `Esc`, type `:wq` and press `Enter`.

If something goes wrong, run `git rebase --abort` and start this question again.

</details>
