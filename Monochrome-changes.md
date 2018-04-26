This page documents what changes I made or will make that don't seem to add any features.

## Code Cleanup
This is a big one. Adding features is easier and cleaner if the code is clean.
And thats what a theme should be. Easy to move things, change things, add things.
Clean code. This comes in a few similar parts.

#### Remove small files that are only referenced once. 
There are several files that are only 2 or three lines, 
and are included in another file only once. It just
makes more sense to inline it, and get rid of a file.

#### Make long files that are only referenced once. 
This seems like it flies in the face of remove small files, 
but it actually has the same goal. simpler, more editable files.
Several files are too long and involve too many parts. 1 large file is just as 
unmanageable as 100 two line files. We're after a healthy middle ground. Where you
can tell which file you want to change, and are confronted with 20ish lines that
pertain to what you wanted to change. And who knows, maybe eventually, we will
reference it again somewhere else.

#### Syntax changes. 
When two things can be accomplished two different ways, choose
the simpler one. or the prettier one. instead of:
 ```
{%if x %}{{x}}{% else %}{{y}}{% endif %}
```
lets instead use: 
```
{{ x | default: y }}
``` 
So much better.

#### namespace removal. 
This one is tricky, cause it may break things.
There are several places where the code says something like `<article id="page">` or
`<section class="section">`. What does this achieve? I don't see a good reason for this.
Of course removing classes, names, or IDs could break the CSS, so I have to be careful here.

#### Whitespace, indenting, etc.
Sure the Jekyll files look fine. great even. But load up the site,
and click view page source. Yikes! So many blank lines and the white space is so messed up. Not sure
if ths can be fixed, but im going to try.
