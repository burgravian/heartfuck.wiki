Hearfuck | Brainfuck | Purpose
--- | --- | ---
a | > | increment the data pointer (to point to the next cell to the right).
b | < | decrement the data pointer (to point to the next cell to the left).
c | + | increment (increase by one) the byte at the data pointer.
d | - | decrement (decrease by one) the byte at the data pointer.
e | . | output the byte at the data pointer.
f | , | accept one byte of input, storing its value in the byte at the data pointer.
g | [ | if the byte at the data pointer is zero, then instead of moving the instruction pointer forward to the next command, jump it forward to the command after the matching ] command.
h | ] | if the byte at the data pointer is nonzero, then instead of moving the instruction pointer forward to the next command, jump it back to the command after the matching [ command.

