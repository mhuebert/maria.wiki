This page is to keep track of ideas and to-do's that should be revisited in the future, when the editor has evolved further.


## Tree editor

At some point we will likely move toward an editor which directly maps to a tree structure, rather than a flat file (but still (de)serializes to valid Clojure code). This will make many new improvements possible and/or easier.

**zebra highlighting** (https://github.com/mhuebert/maria/issues/40#issue-241504842):
> Can we decorate with a class the depth of each expression modulo 2? I'd like to add subtle "zebra highlighting" by setting the background of each expression to an alternating set of very light grays -- like this, but prettier.

**better highlighting** (https://github.com/mhuebert/maria/issues/40#issuecomment-314022117):
> determine the types of things in the code by interrogating the running VM rather than guessing from a lookup table.