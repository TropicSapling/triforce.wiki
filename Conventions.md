## Naming
| Item                      | Convention           |
|---------------------------|----------------------|
| Objects                   | UpperCamelCase       |
| Functions                 | lower case           |
| Variables                 | snake_case           |
| Special primitive objects | SCREAMING_SNAKE_CASE |
| Other special primitives  | \_\_snake_case__     |

Also, in Triforce we prefer [coding like Shakespeare](https://dmitripavlutin.com/coding-like-shakespeare-practical-function-naming-conventions/). Sort of. The above naming conventions are a bit different from the linked post, and this language is not Swift. Another thing worth mentioning is that we don't recommend using 1-letter names unless it's a well known common practice across many popular programming languages. `i` for loops, `f` for *general* function, etc. is alright. But making everything 1 letter like a mathematician does (i.e. `l` for "left") is just confusing and unnecessary.

## Misc.
Braces `{}` should be used around expressions spanning multiple lines, as well as for the classics `func`, `if`, etc. In general, we want to follow conventions from popular programming languages if there is little to no cons of doing so. That way people will feel more familiar.