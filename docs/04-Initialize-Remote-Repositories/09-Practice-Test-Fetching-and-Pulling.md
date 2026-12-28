# Lab - Fetching and Pulling

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/f4f5af52-339c-449f-a291-663bcc7bbca9)

<details>
<summary>1. Information only</summary>

Run every command in this lab inside Sarah's local repository:

```bash
cd /home/sarah/story-blog
```

</details>

<details>
<summary>2. <code>Fetch</code> the information about the changes in the remote.</summary>

```bash
git fetch origin master
```

</details>

<details>
<summary>3. View all the branches, both local and remote.</summary>

```bash
git branch -a
```

</details>

<details>
<summary>4. Merge the remote <code>master</code> branch to local <code>master</code>.</summary>

```bash
git merge origin/master
```

</details>

<details>
<summary>5. Max just pushed another story to remote. Pull all remote changes.</summary>

`git pull` does the fetch and the merge in one step.

```bash
git pull origin master
```

</details>

<details>
<summary>6. What's the name of the new story added by Max?</summary>

```bash
ls
```

The new file is `donkey-and-dog.txt`, so the answer is `The Donkey and the Dog`.

</details>
