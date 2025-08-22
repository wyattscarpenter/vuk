# vuk
The Vuk programming language

VɅK, esoterically (but not really) from "Volapük", is a WIP programming language I am making. It is inspired by leetcode challenges, code golf, haskell, apl, and python. Whenever I imagine an algorithm I am often disturbed by how much effort this takes to translate into a real solution. Vuk is supposed to fix that. Along with some other things.

It is unrelated to https://en.wikipedia.org/wiki/Vuk_(computer), the first result when I google "vuk programming language"; and unrelated to many other vuks in computing.

This is very WIP and everything here is subject to change. I might even abandon the whole project and just double-down on haskell or ML, who knows?

Vuk is interpreted (actually I haven't even written the interpreter yet) in python (lol). It could be compiled and optimized. I may one day add total type inference to it, to allow for typechecking without type annotations.

Vuk is senitive to whitespace, but only in the sense that most programming languages are: whitespace can break apart tokens.

Vuk is implicitly unicode, so (for example) the implementation of vuk uses python's isspace to determine if something is whitespace

In vuk you can write statements on their own lines if you want (vuk is expression-based so you get to pick your own "statements", so to speak), but you're encouraged to write them in-line like running text.

One thing I've always found annoying about haskell as a novice is that with how cool and automatic the arity is it's often quite difficult to tell what's being applied to what, as this is implicit. (In `foo buzz fizz`, is foo eating the buzz and fizz or is buzz eating the fizz? Actually all functions in haskell get "partially applied" so the answer is always technically the latter, but you know what I mean.) Vuk fixes this with operators of explicit arity, but only three of them: , : and `;

Prefix operation of 1-arity: foo,bar

binary operator of 2-arity: :foo bar qux

n-ary variadic operator: `` `foo bar quz fizz buzz;``

I might change ` because it's annoying that it conflicts with markdown formatting.

Note that binary and variadic syntaxes can be interchanged at whim if you want to use a variadic function with 2-arguments. `` `+ 1 2;`` = ``:+ 1 2``

note that in foo,bar,buzz, foo eats bar and then its result eats buzz. To have it go the other way you could use foo ∘ bar,buzz. Or just `foo,(bar,buzz)`. (Maybe it would be fun to make a paren-free language, idk) There also should be a pipeline-style operator that lets you go buzz |> bar |> foo. maybe that should be the default? Hmm...

It's impossible for ,, to occur in a program which is why the text editor makes this a macro key for entering special characters — which vuk uses quite a few of. (Maybe there should be a plaintext macro system as well, like :=>: to make ⇒)

Bang lines of some sort that assign to the "underlined" variable.

Prefix operators for length, and for making a python range i9terator from a length, and for doing python enumerate.

⇒ (=>) for function definitions, and maybe a special one for a cached function and maybe a special one for the main section that should be called when the file is called as a script, with those arguments being taken from the command line.
