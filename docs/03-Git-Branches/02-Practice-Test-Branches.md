# Lab - Branches - checkout, push branch

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/f1029b40-9a1e-4ccc-bca9-46b9d8945ab7/lesson/39af44d8-a989-4895-87cc-483d88da4be2)

<details>
<summary>1. What is a branch in <code>git</code>?</summary>

`pointer to a specific commit in git`

</details>

<details>
<summary>2. What is the default branch of a <code>git</code> repository?</summary>

`master`

</details>

<details>
<summary>3. What's the name of the file created by Sarah?</summary>

```bash
cd /home/sarah/story-blog
git log --name-only
```

The answer is `lion-and-mouse.txt`.

</details>

<details>
<summary>4. To which branch is the <code>lion-and-mouse.txt</code> file committed to in the <code>git</code> repository?</summary>

The first line of the `git log` output shows `(HEAD -> master)`, so the answer is `master`.

</details>

<details>
<summary>5. Create and check out a new branch named <code>story/frogs-and-ox</code>.</summary>

```bash
git checkout -b story/frogs-and-ox
```

</details>

<details>
<summary>6. View the output of the <code>git log</code> command and identify the branch to which <code>HEAD</code> is pointing to now.</summary>

```bash
git log
```

The answer is `story/frogs-and-ox`.

</details>

<details>
<summary>7. Information only</summary>

`HEAD` always points to the last commit on the currently checked-out branch.

</details>

<details>
<summary>8. View the story Sarah has written in the file <code>frogs-and-ox.txt</code>.</summary>

```bash
cat frogs-and-ox.txt
```

</details>

<details>
<summary>9. Stage and commit the incomplete story.</summary>

```bash
git add frogs-and-ox.txt
git commit -m "Add incomplete frogs-and-ox story"
```

</details>

<details>
<summary>10. Now checkout the <code>master</code> branch.</summary>

```bash
git checkout master
```

</details>

<details>
<summary>11. Fix the typo in the <code>lion-and-mouse.txt</code> file and commit the changes.</summary>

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
git commit -am "Fix typo in story title"
```

</details>

<details>
<summary>12. Switch back to the <code>story/frogs-and-ox</code> branch.</summary>

```bash
git checkout story/frogs-and-ox
```

</details>

<details>
<summary>13. Sarah has now finished her story. Check the changes and commit them.</summary>

```bash
git diff
git commit -am "Completed frogs-and-ox story"
```

</details>

<details>
<summary>14. Count the number of branches available in the <code>/home/sarah/website</code> repository, including the <code>master</code> branch.</summary>

```bash
cd /home/sarah/website
git branch
```

The answer is `5`.

</details>

<details>
<summary>15. Which branch was <code>feature/signout</code> created from?</summary>

```bash
git log --oneline --decorate feature/signout
```

The commit just before the latest one is labelled `feature/signup`, so that is the answer.

</details>

<details>
<summary>16. Looking at the commit history of all branches, what's the best graphical representation of the branches in this repository?</summary>

```bash
git log --graph --oneline --decorate --all
```

The graph shows two lines of work that both start from `master`:

* `feature/signup`, followed by `feature/signout`
* `feature/cart`, followed by `feature/checkout`

The answer is `Picture D`.

</details>
