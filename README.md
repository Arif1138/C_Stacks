# Linked stack in C

[stacks.c](stacks.c) implements a last-in, first-out stack using linked nodes. Push adds a new node at the head. Pop returns its value and frees that node. Both operations take O(1) time. Printing the stack visits every node.

## Compile and run

```bash
gcc -std=c11 -Wall -Wextra stacks.c -o stacks
./stacks
```

Enter `1` and a number to push, `2` to pop, or `3` to exit. Push 10 and then 20. The first pop should return 20 and leave 10 on top.
