# x86-to-C-interface-programming-project
This project has vector distance calculations as for it's given specs.

The given problem:

Write the kernel in (1) C program and (2) an x86-64 assembly language.  The kernel must calculate the distances between the coordinate points across two vectors.
*Required to use functional scalar SIMD registers
*Required to use functional scalar SIMD floating-point instructions
Input: Scalar variable n (integer) contains the length of the vector; Vectors X1, X2, Y1, Y2, and Z are single-precision float.

Formula Z[i] = sqrt((X2[i] - X1[i])^2 + (Y2[i] - Y1[i])^2)

Example:
X1 -> 1.5, 4.0, 3.5, 2.0
X2 -> 3.0, 2.5, 2.5, 1.0
Y1 -> 4.0, 3.0, 3.5, 3.0
Y2 -> 2.0, 2.5, 1.0, 1.5

(answer)
Z -> 2.5, 1.58113883, 2.692582404, 1.802775638
