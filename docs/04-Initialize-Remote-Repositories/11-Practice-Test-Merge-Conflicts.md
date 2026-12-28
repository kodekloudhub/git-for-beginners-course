# Lab - Merge Conflicts

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/299037d1-d4d5-4d22-8eb3-b8fc6af3f8d2/lesson/b3cbb4c5-fcf2-4684-ab67-e420c906bf00)

<details>
<summary>1. Information only</summary>

You work as the user `max` in this lab. Go to his repository and look around:

```bash
cd /home/max/story-blog
git status
git log
```

</details>

<details>
<summary>2. Check the <code>story-index.txt</code> file that Max created.</summary>

```bash
cat story-index.txt
```

</details>

<details>
<summary>3. Stage and commit the <code>story-index.txt</code> file.</summary>

```bash
git add story-index.txt
git commit -m "Add index of stories"
```

</details>

<details>
<summary>4. Push the file to the remote repository, and select the response you get.</summary>

```bash
git push origin master
```

The answer is `Rejected`.

</details>

<details>
<summary>5. Read the error message and identify the cause of the failure.</summary>

`The remote contains work that you do not have locally`

</details>

<details>
<summary>6. <code>Pull</code> the remote changes.</summary>

```bash
git pull origin master
```

</details>

<details>
<summary>7. What was the result of the Pull operation?</summary>

`Merge Conflict`

</details>

<details>
<summary>8. Check the <code>log</code> of the <code>origin/master</code> branch and identify who added the <code>story-index.txt</code> file.</summary>

```bash
git log origin/master
```

The answer is `Sarah`.

</details>

<details>
<summary>9. Inspect the file and select the most appropriate statement.</summary>

```bash
cat story-index.txt
```

The lines above `=======` are Max's, and the lines below it are Sarah's. The answer is `Sarah missed the Donkey and Dog story, Max mis-spelt the Lion and Mouse story`.

</details>

<details>
<summary>10. Fix the file, and remove all the extra lines added by GIT.</summary>

```bash
vi story-index.txt
```

Edit the file so that it contains only these lines, then save it:

```
1. The Lion and the Mouse
2. The Frogs and the Ox
3. The Fox and the Grapes
4. The Donkey and the Dog
```

</details>

<details>
<summary>11. Commit the current changes.</summary>

```bash
git commit -am "Resolved merge conflicts and merged story index"
```

</details>

<details>
<summary>12. Push the changes to remote.</summary>

```bash
git push origin master
```

</details>
