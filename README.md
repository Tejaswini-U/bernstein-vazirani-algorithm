# Bernstein–Vazirani Algorithm using Qiskit

## Overview
This project implements the Bernstein–Vazirani quantum algorithm to determine a hidden binary string using a single query.

## Objective
To efficiently identify a secret binary string using quantum computation.

## Methodology
- Initialized qubits and created superposition using Hadamard gates  
- Implemented an oracle to encode the hidden binary string  
- Applied Hadamard transformation to extract the encoded information  
- Measured the output to retrieve the secret string  

## Result
The algorithm successfully identifies the hidden binary string in a single execution.

### Example
Secret string: 101001  
Output: 101001  

## Key Concepts
- Superposition  
- Quantum Oracle  
- Interference  
- Quantum Parallelism  

## Tools Used
- Python  
- Qiskit  
- Google Colab  

## Conclusion
The Bernstein–Vazirani algorithm demonstrates how quantum computing can solve specific problems more efficiently than classical approaches.
