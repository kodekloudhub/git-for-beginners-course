# Lab - Remote repositories

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/6be6dbca-63f7-48e2-96d5-7cd5e8af037c)

<details>
<summary>1. Explore the local repository at <code>/home/sarah/story-blog</code> and check the <code>log</code> to see the number of commits.</summary>

```bash
cd /home/sarah/story-blog
git log --oneline
```

The answer is `5`.

</details>

<details>
<summary>2. How many stories has Sarah written so far? Count the stories in the <code>master</code> branch.</summary>

```bash
ls
```

The answer is `2`.

</details>

<details>
<summary>3. Information only</summary>

It's time to push Sarah's work to a remote repository to share it with the team.

</details>

<details>
<summary>4. Information only</summary>

The labs use Gitea, a lighter alternative to GitHub. Open it with the `Git Portal UI` link above the terminal.

</details>

<details>
<summary>5. Create a remote git repository named <code>story-blog</code> in Gitea using the GUI.</summary>

1. Click `Git Portal UI` and sign in as `sarah` with the credentials given in the question.
1. Click the `+` sign at the top right, then `New Repository`.
1. Set `Repository Name` to `story-blog`.
1. Change `Default Branch` from `main` to `master`.
1. Keep the other options default and click `Create Repository`.

</details>

<details>
<summary>6. Configure the remote repository for the local repository at <code>/home/sarah/story-blog</code>.</summary>

```bash
cd /home/sarah/story-blog
git remote add origin http://gitea:3000/sarah/story-blog.git
```

Check it with:

```bash
git remote -v
```

</details>

<details>
<summary>7. Which command can be used to push data to our remote repo?</summary>

The syntax is `git push <remote repo alias> <remote branch>`.

The answer is `git push origin master`.

</details>

<details>
<summary>8. Push our current stories to the remote git repository.</summary>

```bash
git push origin master
```

Enter the credentials given in the question when `git push` asks for them. The password is not shown as you type.

</details>

<details>
<summary>9. Information only</summary>

Refresh the Gitea page and open `sarah/story-blog` to see the stories you pushed.

</details>

<details>
<summary>10. What is the total disk space consumed by this repository?</summary>

Open `sarah/story-blog` in Gitea. The size is shown on the right, below the description.

The answer is `26 KiB`.

</details>

<details>
<summary>11. How many users can you see in the <code>Gitea</code> tool?</summary>

Go to `Explore` > `Users` and count the users.

The answer is `6`.

</details>

<details>
<summary>12. Who owns the most number of repositories?</summary>

Go to `Explore` > `Repositories` and count the repositories for each user.

The answer is `Tej`, who owns three: `ecommerce`, `project-ideas` and `web-application`.

</details>

<details>
<summary>13. How many commits have been made in Tej's <code>ecommerce</code> repository?</summary>

Go to `Explore` > `Repositories` > `tej/ecommerce`. The number of commits is shown above the file list.

The answer is `19`.

</details>

<details>
<summary>14. Delete the misspelt <code>story-bloggg</code> repository.</summary>

1. Open `sarah/story-bloggg` and click `Settings`.
1. Scroll down to `Danger Zone` and click `Delete This Repository`.
1. Enter `story-bloggg` as the repository name to confirm.
1. Click `Delete Repository`.

</details>
