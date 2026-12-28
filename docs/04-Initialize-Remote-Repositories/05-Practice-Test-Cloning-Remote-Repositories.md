# Lab - Cloning Remote repositories

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/98603f2e-51a0-4029-bea4-5f53c7a1cd42)

<details>
<summary>1. Information only</summary>

Max would like to push his story to the remote repository created by Sarah. The terminal is logged in as `max`.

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
<summary>4. View the <code>Fox and Grapes</code> story that Max has written.</summary>

```bash
cat fox-and-grapes.txt
```

</details>

<details>
<summary>5. Commit the changes with the message <code>Added fox-and-grapes story</code>.</summary>

Git needs to know who Max is before it can commit, so set his email address and name first.

```bash
git config user.email "max@example.com"
git config user.name "max"
git add fox-and-grapes.txt
git commit -m "Added fox-and-grapes story"
```

</details>

<details>
<summary>6. Do we need to add a remote repository, as Sarah did, before pushing?</summary>

```bash
git remote -v
```

The answer is `No, the remotes are already configured as we cloned the repository`.

</details>

<details>
<summary>7. Try to push Max's story to the remote git repository.</summary>

```bash
git push origin master
```

Enter the credentials given in the question when `git push` asks for them. The password is not shown as you type.

The push fails with `User permission denied for writing`. This is expected; continue to the next question.

</details>

<details>
<summary>8. As user <code>sarah</code>, add <code>max</code> as a collaborator with <code>Write</code> permissions.</summary>

1. Click `Git Portal UI` above the terminal and sign in as `sarah` with the credentials given in the question.
1. Open the `sarah/story-blog` repository.
1. Go to `Settings` > `Collaborators`.
1. Search for `max`, select the user and click `Add Collaborator`.
1. Check that the permission shown next to `max` is `Write`.

</details>

<details>
<summary>9. Now push Max's story to the remote git repository.</summary>

```bash
git push origin master
```

Enter the credentials given in the question. This time the push succeeds.

</details>

<details>
<summary>10. Confirm the changes in the remote repository using the GUI.</summary>

Refresh the `sarah/story-blog` page in Gitea. The stories of both Sarah and Max are listed.

</details>
