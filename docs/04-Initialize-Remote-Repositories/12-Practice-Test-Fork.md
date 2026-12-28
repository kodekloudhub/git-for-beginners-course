# Lab - Fork

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/c217cde1-3717-4057-8397-9fdec7b78a13)

<details>
<summary>1. Information only</summary>

A new developer, `jon`, is not part of the team but wants to contribute.

</details>

<details>
<summary>2. What privileges does <code>jon</code> have on the remote <code>story-blog</code> repository?</summary>

1. Click `Git Portal UI` above the terminal and sign in as `sarah` with the credentials given in the question.
1. Open the `sarah/story-blog` repository.
1. Go to `Settings` > `Collaborators`.

The answer is `Read`.

</details>

<details>
<summary>3. How can <code>jon</code> add a story to the <code>story-blog</code> repository?</summary>

With only `Read` access, `jon` cannot push to sarah's repository.

The answer is `By forking sarah's story-blog repo and raising a PR to it from his forked repo`.

</details>

<details>
<summary>4. Log in to the Git Portal UI as <code>jon</code> and fork sarah's <code>story-blog</code> repo.</summary>

1. Sign out of the Git Portal UI, then sign in as `jon` with the credentials given in the question.
1. Click `Explore` at the top and open `sarah/story-blog`.
1. Click `Fork`.
1. Keep all the default options and click `Fork Repository`.

</details>

<details>
<summary>5. Information only</summary>

`Explore` now lists two `story-blog` repositories, one for `sarah` and one for `jon`. The small fork icon next to `jon/story-blog` shows that it is a fork.

</details>

<details>
<summary>6. Clone the forked <code>story-blog</code> repository to <code>/home/jon/</code>.</summary>

Clone jon's fork, not sarah's repository.

```bash
cd /home/jon
git clone http://gitea:3000/jon/story-blog.git
```

</details>

<details>
<summary>7. Commit <code>fox-and-grapes.txt</code> and push it to the <code>master</code> branch of jon's <code>story-blog</code> repo.</summary>

```bash
cd /home/jon/story-blog
git add fox-and-grapes.txt
git commit -m "Added fox-and-grapes story"
git push origin master
```

Enter the credentials given in the question when `git push` asks for them. The password is not shown as you type.

</details>

<details>
<summary>8. Raise a PR from jon's forked repo to sarah's repo.</summary>

1. In the Git Portal UI, signed in as `jon`, open `jon/story-blog` and click `Pull Requests`.
1. Click `New Pull Request`.
1. Set `merge into` to `sarah:master` and `pull from` to `jon:master`.
1. Click `New Pull Request`.
1. Set the title to `Added fox-and-grapes story`.
1. Click `Create Pull Request`.

</details>

<details>
<summary>9. Information only</summary>

`jon` has only `Read` permission on sarah's repo, so there is no `Merge` button for him on the PR.

</details>

<details>
<summary>10. As user <code>sarah</code>, review and merge the PR.</summary>

1. Sign out of the Git Portal UI, then sign in as `sarah` with the credentials given in the question.
1. Open `sarah/story-blog`, click `Pull Requests` and open `Added fox-and-grapes story`.
1. Review the change on the `Files Changed` tab.
1. On the `Conversation` tab, click `Create merge commit`, then click `Create merge commit` again to confirm.

The PR status changes to `Merged`.

</details>

<details>
<summary>11. Information only</summary>

Although `jon` is not part of the team and has only `Read` access, he could contribute to `story-blog` by raising a PR.

</details>
