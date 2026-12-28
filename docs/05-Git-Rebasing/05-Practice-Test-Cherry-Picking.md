# Lab - Cherry picking

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/a6f9b38c-d180-4e22-aabc-786d19f78672/lesson/f9bf8788-ce67-46b4-ae3a-f22f7387db87)

<details>
<summary>1. Check the contents of the <code>story-index.txt</code> file.</summary>

```bash
cd /home/sarah/story-blog
cat story-index.txt
```

The file is empty on the `story/hare-and-tortoise` branch.

</details>

<details>
<summary>2. Information only</summary>

Sarah only wants the commit that updated `story-index.txt`, not the stories written by her team. A cherry pick brings over a single commit.

</details>

<details>
<summary>3. Identify the hash of the last commit that <b>updated the story index file</b> in the <code>master</code> branch.</summary>

```bash
git log master --oneline
```

Two commits have the message `Updated the story index file`. The answer is the hash of the upper one, which is the latest. Use the hash from your own lab.

</details>

<details>
<summary>4. On the working branch <code>story/hare-and-tortoise</code>, cherry pick the commit with the hash identified in the previous step.</summary>

```bash
git checkout story/hare-and-tortoise
git cherry-pick <commit-hash>
```

This gives a merge conflict in `story-index.txt`. Open the file:

```bash
vi story-index.txt
```

Delete the three marker lines that start with `<<<<<<<`, `=======` and `>>>>>>>`, so that only the stories are left, then save the file:

```
1. The Lion and the Mouse
2. The Frogs and the Ox
3. The Fox and the Grapes
4. The Donkey and the Dog
5. The Wolf and the Goat
```

Stage the file and continue:

```bash
git add story-index.txt
git cherry-pick --continue
```

Git opens the `vi` editor with a default commit message. Type `:wq` and press `Enter` to accept it.

</details>
