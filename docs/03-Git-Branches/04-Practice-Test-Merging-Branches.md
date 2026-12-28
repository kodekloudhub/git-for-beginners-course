# Lab - Merging branches

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/a0a3fe69-8cc3-4fc1-8dec-8f3fb823aab4)

<details>
<summary>1. How many stories are currently available in the <code>master</code> branch?</summary>

The lab starts on the `story/frogs-and-ox` branch, so switch to `master` first.

```bash
cd /home/sarah/story-blog
git checkout master
ls
```

The answer is `1`.

</details>

<details>
<summary>2. What's the name of the story in the <code>master</code> branch?</summary>

The file is `lion-and-mouse.txt`, so the answer is `The Lion and the Mouse`.

</details>

<details>
<summary>3. How many branches does the repository currently have?</summary>

```bash
git branch
```

The answer is `2`.

</details>

<details>
<summary>4. Look at the <code>log</code> of the <code>master</code> and <code>story/frogs-and-ox</code> branches and identify how many commits there have been in the past on each branch.</summary>

```bash
git log --oneline master
git log --oneline story/frogs-and-ox
```

The answer is `Master: 2 story/frogs-and-ox: 3`.

</details>

<details>
<summary>5. Information only</summary>

Next you merge the new story, so that `master` has all of the stories.

</details>

<details>
<summary>6. While in the <code>master</code> branch, merge the <code>story/frogs-and-ox</code> branch into <code>master</code>.</summary>

```bash
git checkout master
git merge story/frogs-and-ox
```

Git opens the `vi` editor with a default commit message. Type `:wq` and press `Enter` to accept it.

</details>

<details>
<summary>7. Check the log of the <code>master</code> branch. How many commits does it show now?</summary>

```bash
git log --oneline
```

The answer is `5`.

</details>

<details>
<summary>8. Information only</summary>

Both branches had new commits since they split, so git created a new merge commit. To see this as a graph:

```bash
git log --oneline --graph
```

</details>

<details>
<summary>9. List the files in the master branch and make sure both the stories are visible.</summary>

```bash
ls
```

</details>
