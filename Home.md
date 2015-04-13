This is a Vim plugin that lets you automatically execute arbitrary shell
scripts after specific `autocmd` events are fired while editing certain files.
It does this by looking for specially-named scripts  in your current working
directory (as well as `~/.vimhooks/`) that have names like
`.bufwritepost.vimhook.rb` or `.cursorhold.vimhook.sh` and executes those
scripts whenever &ndash; in this example &ndash; Vim fires the `BufWritePost`
and `CursorHold` `autocmd` events, respectively.

![VimHooks Flow](https://s3.amazonaws.com/pd93f014/vim-hooks-drawing.svg?=1)

VimHook scripts, which I refer to as "hook scripts," or just "hooks"
throughout this document, can live at the project level or at a global level
in `~/.vimhooks/`.  Hooks can be **synchronous** (the default) or
**asynchronous** (in a fire-and-forget sort of way). The `autocmd` triggers
can be **debounced** so hooks are only executed once within a specified
window of time. The stdout produced by hook scripts can be loaded into a
split window that refreshes automatically every time the hook is executed.
Hooks that are configured to run silently will still report stderr when they
exit with a non-zero exit code. Finally, the `:ListVimHooks` command
provides a listing of all enabled and disabled hook scripts available in a
particular session. They are listed in the order they would (synchronously)
execute and can be toggled on and off interactively. You can make edits to
hook scripts on the fly and the changes will be reflected the next time they
are run.

This plugin was motivated by the pain of the save-switch-reload cycle between
editor and browser that eats up so much time in web development. I have
included some [examples](#example-usage) that I think help illustrate how
quickly you can exploit this plugin to speed up that iteration time. While I
have found a number of editors which are able to "live preview" raw CSS changes
or HTML changes, their capabilities almost always end there. How about when you
want to Browserify your JavaScript? And compile and minify your Sass files?
With this plugin you can restart your Jekyll server, you can play around with a
SQL SELECT statement and see the query result in a split window&mdash;hell,
I've even written hook scripts that run a build step and then pipe result over
`ssh` to my laptop where I feed it to `pbcopy` so that I have it in my system
clipboard in order to paste into an cumbersome content-scheduling tool at work
(don't ask).

<!--
I wrote this plugin specifically to ease the write-save-switch-reload pain of
web development, and although my most salient use case so far is the ability to
auto-reload Chrome, Firefox, and Safari tabs after a single file save (`:w`) in
Vim (see obnoxious flashing gif below), I have a feeling there are a lot of
other interesting use cases out there. Recently I've added the ability to use
Vim as a sort of REPL. If you've ever wanted an easy way of hooking arbitrary
shell scripts into Vim events, this plugin is for you.
-->

If you've made it this far, congratulations. In the next sections I'll describe
how to install the VimHooks plugin, give a bit of background on `autocommands`
and events in Vim, and then explain in detail how to use VimHooks, what
additional options are available, and what commands the plugin exposes. If you
are not familiar with `autocommand`s in Vim, run `:help autocommand` for an
overview.

Demos
=====
Here is your obligatory set of live-demo gifs. The first is the original
example I have used since creating this plugin, and the second is one I
created recently, which makes use of the new "buffer output" feature.

### Sass Recompilation and Browser Reload
_Recompile a Sass file and then reload Chrome, Firefox, and Safari using
AppleScript._

![VimHooks Reload GIF](http://g.recordit.co/CITvKXJOFe.gif)

### Vim as REPL
_Execute whatever code you're currently editing and see the result from
stdout opened in a new window._

![VimHooks Buffer Output GIF](https://s3.amazonaws.com/pd93f014/buffer-output-2.gif)

Commands
========
ListVimHooks
------------
The `:ListVimHooks` command takes zero arguments. It opens a new
unmodifiable buffer in a horizontal split which lists all of the VimHook
script files the plugin has found after scanning the current working
directory as well as the `~/.vimhooks/` directory. The enabled hook scripts
are listed before the disabled ones. Helpfully, within each of these
groupings, the _relative order of the hook scripts matches their order of
execution._

There are two sections in this buffer: the **Mappings** section which shows
a "cheat sheet" of the buffer-local mappings and the **Hooks** section
which, for each VimHook script, shows a checkbox indicating the
enabled/disabled state of the script (checked means enabled), the matching
suffix (where `*` represents a UNIX-style blob), the `autocommand` event which
triggers the script, and the path to the script.  The `x` mapping is
particularly useful as it allows you to quickly toggle on and off individual
VimHook scripts as you move between projects that require different hooks.

Pressing `s`, `i`, `o`, or `<CR>` will open the hook file for editing in one
way or another. If you make changes to a hook file and save it, the plugin
will automatically pick up those changes. Isn't that nice? It does this by
listening for `BufWritePost` events on `*vimhook*`-patterned filenames and
re-running `:FindHookFiles` for you.

![ListVimHooks GIF](http://g.recordit.co/o3mon5FhWu.gif)

_Note: this gif is slightly out of date. The :ListVimHooks command has since
been modified to always list active VimHook scripts first at the top of the
**Hooks** section before listing the inactive ones._

The buffer-local mappings are inspired from NERDTree:
- `x` Toggles the enabled/disabled state of a VimHook script (this only has
  an effect when on one of the lines in the "Hooks" section.
- `s` Opens a VimHook script in a vertical split
- `i` Opens a VimHook script in a horizontal split
- `o`, Opens a VimHook script in the previous window. (If not possible, it will open in a vertical split.)
- `<CR>`, Opens a VimHook script in the current window

FindHookFiles
-------------
The `:FindHookFiles` command re-runs the same initializing logic VimHooks
runs when you start Vim with the plugin installed. It will "forget" any VimHook
scripts it may have previously found and re-scan the current working directory
as well as the `~/.vimhooks/` directory. Use this command if you have created a
new VimHook script and want to start using it without closing and re-opening
your entire Vim session.

ExecuteHookFiles
----------------
The `:ExecuteHookFiles` command takes a single argument which is the name of
a Vim `autocmd` you would like to manually "trigger." The event name can be
tab-completed. For example, if you would like to verify the VimHook scripts
listening for the `VimEnter` event are functioning correctly you can manually
fire them off by running `:ExecuteHookFiles VimEnter`.

StopExecutingHooks
------------------
The `:StopExecutingHooks` command will temporarily disable triggering of all VimHook scripts.

StartExecutingHooks
-------------------
The `:StartExecutingHooks` command turns VimHook script triggering back on.

Permissions
============
Ensure that your VimHook scripts have the "execute" bit set. For example,

```
$ chmod u+x .bufwritepost.vimhook.sh
```

If they do not, VimHooks will ask if you want to set the executable bit
before running a script for the first time. If you type `y`, it will run the
above shell command and then execute the hook script. If you type `n`, it
will leave the permissions as-is and then *ignore that script for the
duration of your Vim session.*

![Set Permissions GIF](http://g.recordit.co/I4hxwkypZo.gif)

Which autocmd events are exposed by Vim Hooks?
==============================================
Currently, VimHooks responds to

- `BufAdd`
- `BufNew`
- `VimEnter`
- `VimLeave`
- `BufEnter`
- `BufLeave`
- `BufDelete`
- `BufUnload`
- `BufWinLeave`
- `BufReadPost`
- `BufWritePost`

Adding others is not difficult, but I thought there could be a negative
performance impact if VimHooks was setting up listeners for _every_ Vim
`autocmd` event. I haven't actually tested whether or not this is true because
so far my use cases are covered with the few events listed above.

For reference, the full list of all available `autocmd` events and a
description of what triggers each event is available [in the Vim
documentation](http://vimdoc.sourceforge.net/htmldoc/autocmd.html#autocmd-events)
or by running `:help autocmd-events`. If you want to include other events
manually you can tweak the plugin by just following the example of what is
already in place for `BufWritePost`, `CursorHold`, and the other events listed
above (you'll find them easily by grepping the code). You can also raise an issue
or pull request.

Example Usage
=============
- [Restart your Jekyll preview server on file write](https://github.com/ahw/vim-hooks/blob/master/examples/090.bufwritepost.vimhook.restart-jekyll-server.sh)
- [Reload Chrome tabs on file write](https://github.com/ahw/vim-hooks/blob/master/examples/100.bufwritepost.vimhook.chrome-reloader.sh)
- [Reload Chrome, Firefox, and Safari on file write](https://github.com/ahw/vim-hooks/blob/master/examples/bufwritepost.vimhook.reload-browsers.applescript)
- [Recompile Sass files on file write](https://github.com/ahw/vim-hooks/blob/master/examples/scss.bufwritepost.vimhook.recompile-sass.sh)
- [Execute SQL via sqlite3 on file write](https://github.com/ahw/vim-hooks/blob/master/examples/sql.bufwritepost.vimhook.sh)
- [Dump stdout from a hook into a scratch buffer](https://github.com/ahw/vim-hooks/blob/master/examples/test.js.bufwritepost.vimhook.buffer-output.sh)