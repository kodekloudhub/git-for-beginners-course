# Lab - Install GIT

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/git-for-beginners/module/99d7786d-6e68-4866-8a3b-e01fcfc804b5/lesson/2501a7e3-e0da-4cee-a173-83da35cf12fc)

<details>
<summary>1. Identify the operating system this lab environment is built on.</summary>

```bash
cat /etc/os-release
```

The `NAME` field shows that it is `Alpine`.

</details>

<details>
<summary>2. Install GIT on the system.</summary>

Alpine uses the `apk` package manager.

```bash
sudo apk update
sudo apk add git
```

</details>

<details>
<summary>3. Identify the version of <code>git</code> you just installed.</summary>

```bash
git --version
```

It was `2.49.1` when this page was written. Choose the version that the command shows you.

</details>

<details>
<summary>4. What's the git command used to <b>Show various types of objects</b>?</summary>

List the common commands with a description of each:

```bash
git help
```

The answer is `show`.

</details>

<details>
<summary>5. What's the git command used to <b>List, create, or delete branches</b>?</summary>

Look in the output of `git help` again. The answer is `branch`.

</details>

<details>
<summary>6. What's the git command used to <b>Download objects from another repository</b>?</summary>

Look in the output of `git help` again. The answer is `fetch`.

</details>

<details>
<summary>7. What's the git command used to <b>initialize a new repository</b> or <b>start a working area</b>?</summary>

Look in the output of `git help` again. The answer is `init`.

</details>

<details>
<summary>8. Identify the option used to create a bare repository using the <code>init</code> command.</summary>

Install the manual pages and a viewer for them, then read the page for `git init`:

```bash
sudo apk add git-doc mandoc
git help init
```

For a short summary that doesn't need the manual pages:

```bash
git init -h
```

The answer is `--bare`.

</details>
