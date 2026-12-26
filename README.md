<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="CIS-221-82A---3.LINKED_LIST icon"></p>

<div align="center">

# Sequence (linked list)

**The C++ sequence class again, this time stored as a linked list.**

</div>

Coursework: assignment 3 of CIS-221-82A, Data Structures.

## What it does

A sequence with a current item (`start`, `advance`, `insert`, `attach`, `remove_current`, copy and assignment), built on a linked-list node toolkit instead of an array.

## How to build and test

```sh
g++ sequence_exam.cpp sequence.cpp node.cpp -o sequence_exam && ./sequence_exam
```

## Credits

- `sequence.cpp`: my implementation.
- `sequence.h`, `node.h`, `node.cpp`: course starter code (`main_savitch_5` namespace).
- `sequence_exam.cpp`: test program from the course.
