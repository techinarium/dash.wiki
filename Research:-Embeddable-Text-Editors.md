> WORK IN PROGRESS

**Goal:** Find a suitable text editor to embed into the Dash widget creation interface so widget authors can write code easily.

# The Options

## [Monaco](https://microsoft.github.io/monaco-editor/index.html)

**Pros**
- Basically Visual Studio Code in your browser.
- We can add widget-specific intellisense using their API.

**Cons**
- Kind of huge (2.29 MB)

## [CodeMirror](https://codemirror.net/)

**Pros**
- Lighter weight than the other options (360 KB base with optional addons)
- Themeable with CSS

**Cons**
- Seems to have no real auto-indentation or bracket matching out of the box

## [Ace](https://ace.c9.io/)

Ace seems like a middle ground between Monaco and CodeMirror. It's heavier than CodeMirror and offers more features, but not as many features and doesn't feel as good as Monaco.
