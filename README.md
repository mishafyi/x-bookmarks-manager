# X Bookmarks Manager

Search your X (Twitter) bookmarks by any word, and export them with their pictures and videos.

It's a free browser extension for [Chrome](https://chromewebstore.google.com/detail/aiolegikfcecobjciohldjcefmmkjepc),
[Edge](https://microsoftedge.microsoft.com/addons/detail/ggbccconikbdiepgcmlafapbiacgacoo) and
[Firefox](https://addons.mozilla.org/firefox/addon/x-bookmarks-manager/). This repository holds its manual, sample files and
[changelog](CHANGELOG.md), not its source code.

![The word "bread" typed over saved posts, and the posts that hold it](images/find.jpg)

## Bring all your X bookmarks into your browser

1. Add the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/aiolegikfcecobjciohldjcefmmkjepc),
   [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ggbccconikbdiepgcmlafapbiacgacoo) or
   [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/x-bookmarks-manager/).
2. Its page opens by itself. Later you open it from the toolbar; a new extension hides behind the puzzle piece.
3. Choose a folder, such as a new one named "X bookmarks". Your posts go there as spreadsheets and a backup file, and stay if you remove
   the extension. "Go on without a folder" keeps them in the browser only. Firefox has no such folder: there you go straight to the next step.
4. Press Allow x.com and start (in Firefox: Get my bookmarks and posts). Your browser asks once for access to x.com, and the extension uses
   the sign-in you already have there: no password.
5. Leave the tab open until it's done. Your bookmarks and the posts you wrote come in side by side, with a count for each.

The first sync reads the whole list, about a hundred bookmarks every few seconds, and waits when X asks it to. You can stop it: the next one
goes on from there. Later syncs only look for what's new and take seconds. What you bookmark in this browser afterwards comes in by itself.

![A sync: 3,000 bookmarks so far, and all 360 posts of one's own](images/sync.jpg)

## Find a post again

Type any word of it. Or pick the person who wrote it, a month, or a tag of your own. A post stays in your library even when it, or its
author, disappears from X.

![Posts with the tag "money"](images/tags.jpg)

X has a search field for bookmarks too. [What it can do, and what it can't](https://x-bookmarks-manager.myclaudeapp.com/search-x-bookmarks/).

## Export your X bookmarks

Press Export. It takes everything, or only what you searched for. The samples come from made-up posts.

- **CSV,** for Excel, Numbers and Google Sheets. [See a sample](samples/x-bookmarks.csv)
- **Markdown,** all posts in one file. [See a sample](samples/x-bookmarks.md)
- **A note for each post,** for Obsidian: with author, date, link and your tags. [See a sample](samples/obsidian-note.md)
- **JSON,** for scripts and other tools. [See a sample](samples/x-bookmarks.json)
- **A web page,** to read in any browser, or a **PDF.**

With one switch the pictures and videos come along in their best quality, all in one ZIP file.

![The export window, with six formats and a switch for pictures and videos](images/exporting.jpg)

## Keep a copy

The folder you chose holds a copy of all posts and tags, kept up to date while the extension's page is open; Settings changes it. Save a
copy makes the same file once, in Firefox too. Bring back from a copy reads it on any computer.

To try the extension without an X account, bring back [this file](samples/saved-posts.json): 30 made-up posts.

## Questions

### Is it free?

Yes. There's no paid part, no limit and no account.

### Does it get all my bookmarks?

It reads the list until X has no more to give.

### Where are my posts kept?

In your browser, on your computer. There's no server of ours. Details are in the
[privacy policy](https://x-bookmarks-manager.myclaudeapp.com/privacy/).

### Does it change anything on X?

No. It only reads your own two lists: your bookmarks and your posts.

### Is it made by X?

No. It isn't made by or connected with X Corp. X's terms don't allow programs to read its website, so whether to use it is your decision.

### Why does it say I'm not signed in?

It reads your lists through the x.com sign-in of this browser. Open x.com, sign in and sync again.

## Report a problem

[Open an issue](https://github.com/mishafyi/x-bookmarks-manager/issues) and say what happened, in which browser, and which version of the
extension you have (its Settings show it). Issues are public: leave out private posts. To write privately:
x-bookmarks-manager@zerogtalent.com.

[Website](https://x-bookmarks-manager.myclaudeapp.com/) ·
[How to search your X bookmarks](https://x-bookmarks-manager.myclaudeapp.com/search-x-bookmarks/)
