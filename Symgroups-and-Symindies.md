TODO ...

```C
decl symgroup  + - * / for scope
decl symindies { } [ ] for scope
```

2 built-in symgroups: alphanum, whitespace

2 built-in symindies: `(`, `)`

Symbols part of the same symgroup that are next to eachother form a token. Every symindie is its own token. Maybe I should just rename `symindies` to `symtokens`... but the former sounds funnier :P