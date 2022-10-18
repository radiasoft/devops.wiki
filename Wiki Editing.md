# Getting started

Cloning a wiki into your editor:
```bash
gcl devops.wiki
cd devops.wiki
```

Now you can edit and version control just like how you edit code in your editor with git.

# Things to remember

## Images
If the wiki has images, make sure images are in the repo itself (this important for backups
and editing).

## Highlighted Codeblocks
Make sure "fences" have labels (sh, text, ruby, etc).
For example if you are going to include a python snippet in triple backticks (\```...\```),
prefix the triple backticks with the language fence. For example:<br>
\```python <br>
...<br>
\```<br>
This will make markdown use the appropriate syntax highlighting for the language.
More on [highlighted codeblocks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks).


## Links
Rember to include links to other pages that are relevant. Include relevant links within the
page as well.
Link syntax: <br>
```md
[<This is the link text>](<URL>)
```
or if within a page you can use the anchors created for all sections with #, ##, ...
```md
#<anchor target>


[<This is the link text>](#<anchor target>)
```

## Avoid long lines

When writing a wiki, hit return, don't write one long line. Long lines makes it
difficult to diff changes made across commits.

9927e6e

92a95cb

When editing and collaborating on a wiki think of it like
a program more than an mail message.