In Triforce, every symbol (any UTF-8 code point) is either part of a group or is independent. We call groups of symbols for *symgroups* and independent symbols for *symindies*. These concepts are used for parsing of the language. But what is probably more interesting is that it allows you, the language user, to have a say in how things are parsed. More specifically, it gives you some control over the *tokenisation* phase of compilation.

During the tokenisation phase, symbols form tokens in a way decided by this system. TODO...

Below is an example showing the syntax for declaring symgroups and symindies:

```
decl tokblock enclosed by // \n with escaper \ for scope
decl tokblock enclosed by /* */ with escaper \ for scope
decl tokblock enclosed by "  "  with escaper \ for scope
decl tokblock enclosed by '  '  with escaper \ for scope

decl symgroup  + - * / = % for scope    // ex tokens: `+`, `++`, `**`, `**=`
decl symindies { } [ ] " ' for scope    // ex tokens: `{`, `}`, `[`, `"`
```

2 built-in symgroups: alphanum, whitespace

2 built-in symindies: `(`, `)`

Symbols part of the same symgroup that are next to eachother form a token. Every symindie is its own token. Maybe I should just rename `symindies` to `symtokens`... but the former sounds funnier :P