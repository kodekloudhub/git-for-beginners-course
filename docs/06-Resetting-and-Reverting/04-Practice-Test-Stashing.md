# Lab - Stashing

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/6d339cba-e512-4329-a340-dccbb0454385/lesson/45ba4652-f090-46df-826f-787a596d2fd9)

<details>
<summary>1. Information only</summary>

Sarah is half way through a story in its own branch when Max tells her about a typo in the `Lion and Mouse` story.

</details>

<details>
<summary>2. <code>stash</code> the current changes before heading over to the <code>master</code> branch to fix the typo.</summary>

```bash
cd /home/sarah/story-blog
git stash
```

</details>

<details>
<summary>3. Checkout the master branch and fix the typo in the title of <code>lion-and-mouse.txt</code>.</summary>

```bash
git checkout master
```

Open the file in `vi` and change `LIOON` to `LION` in the title, then save it:

```bash
vi lion-and-mouse.txt
```

Or make the same change with one command:

```bash
sed -i 's/LIOON/LION/' lion-and-mouse.txt
```

Then commit it:

```bash
git commit -am "Fixed title error"
```

</details>

<details>
<summary>4. Checkout the <code>story/frogs-and-ox</code> branch and pop the stash to retrieve the stashed changes.</summary>

```bash
git checkout story/frogs-and-ox
git stash pop
```

</details>

<details>
<summary>5. Checkout the <code>story/multi-part-story</code> branch and find the list of stories that were stashed.</summary>

```bash
git checkout story/multi-part-story
git stash list
```

The answer is `3`.

</details>

<details>
<summary>6. Figure out what files are stashed in <code>stash@{0}</code>, <code>stash@{1}</code> and <code>stash@{2}</code> respectively.</summary>

```bash
git stash show stash@{0}
git stash show stash@{1}
git stash show stash@{2}
```

The answer is `story3.txt, story2.txt, story1.txt`.

</details>

<details>
<summary>7. In what order were the files pushed to the stash, from first (earliest) to last (latest)?</summary>

`stash@{0}` is always the latest stash, and the highest number is the earliest. The answer is `story1.txt, story2.txt, story3.txt`.

</details>

<details>
<summary>8. If we were to pop the stash now, which file would be retrieved?</summary>

`git stash pop` retrieves the latest stash, `stash@{0}`. The answer is `story3.txt`.

</details>
