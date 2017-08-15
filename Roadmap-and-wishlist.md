## Interval/timer

Once we have moved to a card-based display for per-expression "output", I think it would be interesting to add the `interval` function from cells. The implementation I have in mind is one where the expression thus wrapped would run repeatedly, each time updating the component view that it produces.

We would want to make it such that:
- we never have more than one interval running for any code block
- re-eval'ing the code would (on success) switch to the new function, on failure kill the interval and switch to an error card
- the card for an active block would have a "stop sign"-ish icon to stop the interval
- some dynamic variables are bound in the interval fn, like `*mouse-x*` and `*mouse-y*` (adjusted so the card's top/left is 0/0)

It would also be nice if each `interval`'d expression kept a counter from when it started running, `inc`ing it at each callback. Maybe `*tick*`? This would make for a nicer Processing-like experience for animations.

## Card sharing

A publishing mechanism not just for the source code of a buffer (i.e. similar to our current gists), but rather for the "card view" of a project, which is then like a micro-webapp.

## Copy/paste of shapes
It would be nice if selecting and copying a shape (and similarly with other special output) from the output pane copied the source code to produce it.

## Better docstrings

An override of built-in docstrings with beginner-friendly examples would be nice. There have been some efforts in this direction (eg. https://github.com/ericnormand/ultra-docstrings).


## Tree editor

At some point we will likely move toward an editor which directly maps to a tree structure, rather than a flat file (but still (de)serializes to valid Clojure code). This will make many new improvements possible and/or easier.

**zebra highlighting** (https://github.com/mhuebert/maria/issues/40#issue-241504842):
> Can we decorate with a class the depth of each expression modulo 2? I'd like to add subtle "zebra highlighting" by setting the background of each expression to an alternating set of very light grays -- like this, but prettier.

**better highlighting** (https://github.com/mhuebert/maria/issues/40#issuecomment-314022117):
> determine the types of things in the code by interrogating the running VM rather than guessing from a lookup table.

## Namespace Browser

The dir command lists all of the defs of a namespace, but we should probably have a more helpful namespace browser which also includes referred names, eg. everything in ns-map.

- The namespace browser could be a primary way for users to inspect the structure and state of an app
- Namespaces can be (de)serialized from/to different datastores (eg. gists, zip archive, database), and be the basis for version control
- Can port a bunch of stuff from here (not self-host friendly): https://github.com/franks42/cljs-info/blob/master/src/cljs_info/ns.clj
- Shorter term idea: create a fn to detect a leading ns form in a file. When present, use the namespace's name for current title instead of the filename.

## Select, copy, and paste cells

Selections currently work only within cells. It would be nice to be able to select across cell boundaries, for copy/paste of larger sections of a namespace. It may not be practical to do this until we have our own tree-based editor implementations for both code and prose cells.

