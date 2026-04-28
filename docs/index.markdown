---
layout: spec
latex: true
---

Submit to Autograder by 11:55 pm Thu 3/26

[Starter Code](https://eecs479.github.io/lab-8/starter_code.zip)

[Qiskit Tutorials](https://docs.quantum.ibm.com/)

## Quantum Phase Estimation

Shor's algorithm works by using Quantum Phase Estimation to estimate the period of the modulus function \((a^x \mod N)\). We have provided a quantum gate implementation of the modulus operation within the function `c_amod15`, as well as an inverse QFT gate.

Within `run_shor_circ`, implement the circuit shown in the PDF, run one simulation, and return the measurement in decimal.

![Placeholder: Shor circuit for QPE period finding](assets/images/image.png)

Note that you don't need to concatenate the modulus gate multiple times on a given control qubit, because you can specify the `power` as an argument to the function.

You must then implement Euclid's algorithm in `euclid_gcd` to find the greatest common divisor between two numbers. See the lab slides for a walkthrough on how this works.

Finally, complete the implementation of `shors_alg` to calculate the factors of 15. We will test this function passing in starting values of `3`, `7`, and `15`. You should match any line with `@@@` in the provided output files.

You should store the smaller factor in `fact_a` and the larger factor in `fact_b`.
