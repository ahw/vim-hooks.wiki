When some event **E** is fired from a Vim buffer named **F** (i.e., the
filename), VimHooks looks through the list of all hook scripts in the
current working directory and `~/.vimhooks/`, and executes those
hooks whose **event** property is **E** and whose **matching suffix**
property matches **F**.<sup>1</sup> These and other properties are embedded
in the hook script filename itself and follow a specific naming pattern so
that the plugin can parse them out. This pattern is described below.
<!-- The **matching suffix** matches **F** when **F** ends in **matching suffix**.-->

VimHook naming pattern
----------------------
![VimHook Naming Structure](https://s3.amazonaws.com/pd93f014/vimhook-naming-diagram.svg?v=4)

Property                       | Description
---                            | ---
**leading dot** (optional)     | Doesn't matter whether the file is hidden or not.
**sort key** (optional)        | There can be multiple VimHooks set to trigger on the same `autocmd` event, and they are executed in lexicographical order. If it is important that certain hooks execute in a specific order, you can add one or more digits in this space to ensure the ordering is correct.
**matching suffix** (optional) | Assuming the **event** property has matched, a VimHook will trigger for all files ending with this matching suffix. If **matching suffix** is "js", the hook wil trigger for all files ending in "js". When matching suffix is "main.js" the hook will trigger for all files ending in "main.js" (including "main.js" itself). If there is no matching suffix the hook becomes global: it will trigger for all files. The matching suffix can contain dots.
**event**                      | The name of the `autocmd` event the hook is triggered on. Case insensitive.
**"vimhook"**                  | Identifies this as a VimHook script. Nothing after "vimhook" is parsed out by the plugin.

Note that in general, each component of the pattern is separated by a "." from
the other components, though the **matching suffix** can itself contains dots
and VimHooks knows how to accommodate these. When you leave off one of the
optional pattern components (e.g., **sort key**) you do not need to include the
dot marking its place. Thus, `bufwritepost.vimhook.sh`,
`js.bufwritepost.vimhook.rb`, and `.001.foo.bar.py.bufwritepost.vimhook.js`
are all valid VimHook filenames.

Arguments provided to a hook script
-----------------------------------
Each script is passed (1) the name of the current buffer and (2) the triggered event
name as command-line arguments, in that order. So in a Bash shell script you
could, for example, use `$1` and `$2` to access these values.

#### Footnotes
<sup>1</sup> Actually, VimHooks only iterates over all the hook files for the
very first trigger of some new filename/event combination. It then populates a cache
which is accessed whenever that same filename/event combination is fired
again.