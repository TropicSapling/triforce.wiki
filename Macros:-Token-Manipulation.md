In Triforce, every symbol (any UTF-8 code point) is either part of a group or is independent. We call groups of related symbols for *symgroups* and independent symbols for *symindies*. These concepts are used for parsing of the language. But what is probably more interesting is that it allows you, the language user, to have a say in how things are parsed. More specifically, it gives you some control over the *tokenisation* phase of compilation.

During the tokenisation phase, symbols form [lexical tokens](https://en.wikipedia.org/wiki/Lexical_analysis#Token) in a way decided by this system. I think it's best explained with an example. Imagine we have typed in this:

`Some tokens along with // this symblock`

Every character here is part of the `default` symgroup. Every space is part of the `whitespace` symgroup. And `//` starts a `linecomment` *symblock*. What is a symblock? Well, it is a block of symbols enclosed by 2 enclosers (in this case `//` and newline), forming a token. Let's mark that:

`Some tokens along with |// this symblock|`

I'm using `|` here to mark the "walls" of tokens. Now, the rest is parsed by separating symbols part of different symgroups with these walls:

`|Some| |tokens| |along| |with| |// this symblock|`

As you can see, we got this list of tokens: `Some`, ` `, `tokens`, ` `, `along`, ` `, `with`, ` `, `// this symblock`.

There's one more thing though: symindies. Every symindie independently forms its own token. So if `[` and `]` are symindies, this:

`Some [[tokens]] along with |// this symblock|`

Gets tokenised like this:

`|Some| |[|[|tokens|]|]| |along| |with| |// this symblock|`

Here we got this list of tokens: `Some`, ` `, `[`, `[`, `tokens`, `]`, `]`, ` `, `along`, ` `, `with`, ` `, `// this symblock`

--------

Below are some examples showing the syntax for declaring symblocks, symgroups and symindies:

![Examples](https://github.com/TropicSapling/triforce/blob/master/img/wiki/token_manipulation.PNG)

Pretty cool! But some things are so special that they need to (or are better left) built-in:
- `linecomment` is a built-in symblock for, you guessed it, `// one-line comments`
- `default` is a built-in symgroup for every symbol not in another symgroup
- `whitespace` is a built-in symgroup for space, tabs, newlines, etc.
- `(` and `)` are built-in symindies