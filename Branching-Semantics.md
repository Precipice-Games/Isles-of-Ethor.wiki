### Overview

Below is a breakdown of common semantic branch names and what each of them are for.

### Why We Branch Out from Issues

If you haven't already, please watch this very short [video](https://www.youtube.com/watch?v=vAeLYrR6748) (<1min) on how to branch out from an issue.

The main reason we **branch out** from issues is because they are the items that we see on the [project board](https://github.com/orgs/Precipice-Games/projects/21). Branching out from them makes it very easy to track our work.

### Semantic Issue Naming

The most common prefix you will be using is "issue," like so:

<p>
<img src="https://github.com/user-attachments/assets/dcc773d1-a245-478d-97de-442582425495" alt="Branch Example" width="60%" style="max-width: 100%;">
</p>

This allows you and your team members to understand the purpose of that branch. The **issue number** allows them to quickly reference more information on the website as well.

Additionally, other Git GUIs, like [GitKraken](https://www.gitkraken.com/), are able to recognize these conventions and sort them accordingly.

<p>
<img src="https://github.com/user-attachments/assets/d0702037-4246-4a57-a564-323e6ea43ca3" alt="GitKrakenExample" width="70%" style="max-width: 100%;">
</p>

### Other Common Branching Semantics

Below is a list of other common branching prefixes:

**feat**
* Helpful for anytime you are adding or working on a specific feature.
* Great keyword if you are branching out from a pre-existing issue branch.
* For example:

```
issue/37-add-player-movement
     |
     --- feat/crouch-mechanic
     |
     --- feat/sprint-mechanic
```

**test**
* Looking to quickly test something out, but you don't want to fully commit to it.

**refactor**
* Refactoring production code, but not changing any actual features or behaviors.
* e.g., renaming variables

**fix**
* Maybe you fixed a bug or feature in your code.
* Branching out and committing your changes on that new branch ensures the safety of this change.
* Often times, this is connected to a **specific issue** created to solve a bug.

**hotfix**
* Very similar to fix, although it's usually done more spontaneously.
* Usually an issue was _not_ created in relation to this bug because it popped up out of nowhere.

**chore**
* No production code changes.
* Simply focused on cleaning up files, deleting/removing old scripts.

**docs**
* Changes to documentation, notes, and even comments.