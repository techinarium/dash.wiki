> VERDICT: We should probably go with CodeMirror

**Goal:** Find a suitable text editor to embed into the Dash widget creation interface so widget authors can write code easily.

# The Options

## [Monaco](https://microsoft.github.io/monaco-editor/index.html)

**Pros**
- Basically Visual Studio Code in your browser.
- We can add widget-specific intellisense using their API.

**Cons**
- Kind of huge (2.29 MB)
- Claims to not support mobile browsers, so widget editing would not be responsive.

## [CodeMirror](https://codemirror.net/)

**Pros**
- Lighter weight than the other options (360 KB base with optional addons)
- Themeable with CSS
- Comprehensive API - basically guaranteed to do everything we need and more.

**Cons**
- Auto-indentation and bracket matching are included as separate modules that need to be loaded.

## [Ace](https://ace.c9.io/)

Ace seems like a middle ground between Monaco and CodeMirror. It's heavier than CodeMirror and offers more features, but not as many features and doesn't feel as good as Monaco.
