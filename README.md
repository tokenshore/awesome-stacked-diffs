# Awesome Stacked Diffs

A curated list of open source tools, review systems and guides for working with stacked diffs (also called stacked pull requests or stacked branches).

A large change is hard to review in one piece. With stacked diffs you split it into a chain of small changes, each built on the one before it, and send each one for review on its own: the first adds a data model, the second the API that uses it, the third the user interface. Reviewers read one focused change at a time, and you keep working on the next layer while the earlier ones are in review. The hard part is the bookkeeping: when a change lower in the stack is edited, everything above it has to be rebased, and every pull request has to point at the right base branch. The tools in this list do that bookkeeping for Git, GitHub, GitLab and other forges, and some version control systems build the idea in from the start.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Command-line tools for Git](#command-line-tools-for-git)
- [Tools for Jujutsu](#tools-for-jujutsu)
- [Version control systems with stacking built in](#version-control-systems-with-stacking-built-in)
- [Code review systems](#code-review-systems)
- [Helpers for editing a stack](#helpers-for-editing-a-stack)
- [Guides and articles](#guides-and-articles)
- [Related lists](#related-lists)

## Command-line tools for Git

- [av](https://github.com/aviator-co/av) - Command-line tool from Aviator for creating, syncing and submitting stacked branches as GitHub pull requests.
- [Charcoal](https://github.com/danerwilliams/charcoal) - Community fork of the open source Graphite command-line tool for creating and submitting stacked pull requests.
- [ez-stack](https://github.com/rohoswagger/ez-stack) - Stacked pull request command-line tool aimed at coding agents, with worktree management and one pull request per change.
- [gh-stack](https://github.com/github/gh-stack) - GitHub's official GitHub CLI extension for creating stacked branches, keeping them rebased and setting each pull request's base branch.
- [ghstack](https://github.com/ezyang/ghstack) - Submits each commit on a branch as its own GitHub pull request, so that a stack of commits becomes a stack of reviews.
- [Git Town](https://github.com/git-town/git-town) - Git extension with high-level commands for branch workflows, including creating, syncing and shipping stacked changes.
- [git-branchless](https://github.com/arxanas/git-branchless) - Suite of Git tools for working with commits instead of branches, with a commit graph view, undo and in-memory rebases of whole stacks.
- [git-gud](https://github.com/mrmans0n/git-gud) - Stacked-diffs command-line tool for GitHub and GitLab, inspired by Gerrit, Phabricator and Graphite.
- [git-machete](https://github.com/VirtusLab/git-machete) - Organises related branches into a tree, shows which ones need a rebase or merge, and keeps their pull requests in sync.
- [git-pile](https://github.com/keith/git-pile) - Stacked-diff workflow for GitHub where you commit on one branch and each commit becomes its own pull request.
- [git-spice](https://github.com/abhinav/git-spice) - Manages stacks of Git branches, restacks them after changes and submits them as GitHub or GitLab pull requests.
- [git-stack](https://github.com/gitext-rs/git-stack) - Stacked branch management for Git that shows the stack, rebases it onto upstream and pushes ready branches.
- [git-stk](https://github.com/lararosekelley/git-stk) - Git-native stacked branch helper with GitHub, GitLab and Gitea/Forgejo integration.
- [revup](https://github.com/Skydio/revup) - Uploads a set of commits once and creates or updates several relative GitHub pull requests, with revision tracking between uploads.
- [spr (ejoffe)](https://github.com/ejoffe/spr) - Creates and updates one GitHub pull request per commit, so a branch of commits becomes a stack of pull requests.
- [spr (spacedentist)](https://github.com/spacedentist/spr) - Submits individual, amendable and rebaseable commits to GitHub as pull requests, in the Phabricator style.
- [stack-pr](https://github.com/modular/stack-pr) - Command-line tool from Modular for submitting and updating stacked pull requests on GitHub.
- [StGit](https://github.com/stacked-git/stgit) - Stacked Git, which manages a stack of patches on top of a Git branch and lets you reorder, edit and refresh them.
- [stkd](https://github.com/tokenshore/stkd) - Graphite-compatible command-line tool for stacked pull requests on GitHub and GitLab, with an MCP server for coding agents (maintained by the list authors).

## Tools for Jujutsu

- [jj-ryu](https://github.com/dmmulroy/jj-ryu) - Pushes Jujutsu bookmark stacks to GitHub and GitLab as chained pull requests.
- [jj-spr](https://github.com/jennings/jj-spr) - Adaptation of spr for Jujutsu that turns changes into stacked GitHub pull requests.
- [jj-stack (bos)](https://github.com/bos/jj-stack) - Creates and updates stacked GitHub pull requests from a Jujutsu change graph.
- [jj-stack (keanemind)](https://github.com/keanemind/jj-stack) - Creates stacked GitHub pull requests from Jujutsu bookmarks.
- [LazyJJ](https://github.com/LazyJJ-dev/LazyJJ) - Ready-made Jujutsu configuration and aliases for stacked pull request workflows.
- [stakk](https://github.com/glennib/stakk) - Bridges Jujutsu bookmarks to stacked pull requests on GitHub or Forgejo.

## Version control systems with stacking built in

- [GitButler](https://github.com/gitbutlerapp/gitbutler) - Git client with virtual and stacked branches that can be pushed as dependent pull requests (source-available under the Functional Source License, converting to MIT).
- [Jujutsu](https://github.com/jj-vcs/jj) - Git-compatible version control system where every change can be edited in place and descendants are rebased automatically.
- [Mercurial evolve](https://www.mercurial-scm.org/doc/evolution/) - Mercurial extension for safely rewriting and sharing history, used for stacked changesets.
- [Sapling](https://github.com/meta/sapling) - Source control system from Meta with first-class stacks of commits and a `pr` command for stacked GitHub pull requests.

## Code review systems

- [Gerrit Code Review](https://github.com/GerritCodeReview/gerrit) - Code review system where each commit is a change and dependent commits form a relation chain that is reviewed in order.
- [Phorge](https://github.com/phorgeit/phorge) - Community fork of Phabricator, whose Differential tool reviews stacked revisions with dependencies between them.
- [ReviewStack](https://reviewstack.dev) - Web interface from the Sapling project for reviewing stacked GitHub pull requests one commit at a time.

## Helpers for editing a stack

- [git-absorb](https://github.com/tummychow/git-absorb) - Creates fixup commits automatically and assigns each staged hunk to the commit lower in the stack that it belongs to.
- [git-revise](https://github.com/mystor/git-revise) - Fast in-memory rebases and fixups for editing commits in the middle of a stack.

## Guides and articles

- [Git Town: stacked changes](https://www.git-town.com/stacked-changes) - Git Town's guide to building, syncing and shipping a stack of dependent branches.
- [Jujutsu: working with GitHub](https://jj-vcs.github.io/jj/latest/github/) - Jujutsu documentation on pushing bookmarks and updating pull requests, including stacks.
- [Sapling introduction](https://sapling-scm.com/docs/introduction/) - Introduction to Sapling's stack-oriented workflow and its commands.
- [Stacked Diffs Versus Pull Requests](https://jg.gg/2018/09/29/stacked-diffs-versus-pull-requests/) - Essay by Jackson Gabbard comparing the stacked-diff workflow used at Facebook with branch-based pull requests.
- [stacking.dev](https://www.stacking.dev/) - Introduction to the stacked pull request workflow, its benefits and the tools that support it.

## Related lists

- [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators) - Tools for running and coordinating several AI coding agents.
- [awesome-git](https://github.com/dictcp/awesome-git) - Git tools, extensions and resources.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by tokenshore, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
