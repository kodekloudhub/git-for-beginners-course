# Lab - Pull Requests

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/180214d6-c269-41dc-87e8-753a0b852823)

<details>
<summary>1. Information only</summary>

In this lab `max` writes the story and opens the pull request (PR), `tom` reviews and approves it, and `sarah` merges it. Do not merge the PR before the question that asks for it.

</details>

<details>
<summary>2. As user <code>max</code>, clone the remote repo to his home directory, <code>/home/max</code>.</summary>

```bash
cd /home/max
git clone http://gitea:3000/sarah/story-blog.git
```

</details>

<details>
<summary>3. Check the contents and the commit history of the cloned repository.</summary>

```bash
cd /home/max/story-blog
ls
git log
```

</details>

<details>
<summary>4. Max has written his story about the <code>Fox and Grapes</code>. What's the status of the file in the git repo?</summary>

```bash
git status
```

The answer is `Untracked`.

</details>

<details>
<summary>5. Commit the story to a new branch named <code>story/fox-and-grapes</code> with the commit message <code>Added fox-and-grapes story</code>.</summary>

```bash
git checkout -b story/fox-and-grapes
git add fox-and-grapes.txt
git commit -m "Added fox-and-grapes story"
```

</details>

<details>
<summary>6. Push Max's story to the <code>story/fox-and-grapes</code> branch of the remote git repository.</summary>

```bash
git push origin story/fox-and-grapes
```

Enter the credentials given in the question when `git push` asks for them. The password is not shown as you type.

</details>

<details>
<summary>7. Create a Pull Request to merge Max's <code>story/fox-and-grapes</code> branch into the <code>master</code> branch.</summary>

1. Click `Git Portal UI` above the terminal and sign in as `max` with the credentials given in the question.
1. Open the `sarah/story-blog` repository and click `Pull Requests`.
1. Click `New Pull Request`.
1. Set `merge into` to `sarah:master` and `pull from` to `sarah:story/fox-and-grapes`.
1. Click `New Pull Request`.
1. Set the title to `Added fox-and-grapes story`.
1. Click `Create Pull Request`.

</details>

<details>
<summary>8. Add <code>tom</code> as a reviewer.</summary>

1. On the PR page, click the gear icon next to `Reviewers` on the right.
1. Select `tom`, then click outside the menu to close it.

</details>

<details>
<summary>9. Review and approve the PR as user <code>tom</code>.</summary>

1. Sign out of the Git Portal UI, then sign in as `tom` with the credentials given in the question.
1. Open `sarah/story-blog`, click `Pull Requests` and open `Added fox-and-grapes story`.
1. Click the `Files Changed` tab, then the `Review` button.
1. Click `Approve`.

</details>

<details>
<summary>10. Log in as user <code>sarah</code> and merge the PR.</summary>

1. Sign out of the Git Portal UI, then sign in as `sarah` with the credentials given in the question.
1. Open `sarah/story-blog`, click `Pull Requests` and open `Added fox-and-grapes story`.
1. Click `Create merge commit`, then click `Create merge commit` again to confirm.

The PR status changes to `Merged`.

</details>

<details>
<summary>11. Information only</summary>

The PR has been merged. Open `sarah/story-blog` to see the story in the `master` branch.

</details>
