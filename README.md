pi-save-md
==========

A pi extension that saves the latest assistant response on the active session
branch as Markdown.


Usage
-----

~~~~ text
/save-md name
~~~~

This writes `name.md` relative to Pi's current working directory. Supplying the
`.md` suffix is optional.

The extension preserves the assistant's Markdown text, excludes thinking and
tool-call blocks, and refuses to overwrite an existing file.

Adapted from Dillon Mulroy's [save-md extension].

[save-md extension]: https://github.com/dmmulroy/.dotfiles/tree/main/home/.pi/agent/extensions/save-md


License
-------

This repository is for personal use. Feel free to fork and adapt for your own
needs.
