# Qiskit notes

A day-by-day record of learning quantum computing with Qiskit. Each notebook mixes hand calculations (in LaTeX) with code that checks them using exact statevectors and shot-based simulation.

## Contents

### Week 1: Foundations and notation
| Day | Notebook | What it covers |
|---|---|---|
| 1 | `01_basics.ipynb` | Setup, first Bell circuit, tensor products, Qiskit qubit ordering |
| 2 | `02_cnot_and_braket.ipynb` | CNOT matrix by hand, (H ⊗ I)\|00⟩, bra-ket basics |
| 3 | `03_ordering_drills.ipynb` | Qubit-ordering drills (circuits A to J) |
| 4 | `04_single_qubit_gates.ipynb` | X, Y, Z, H, S, T gates, eigenstates, XZ = −ZX, Bloch sphere |
| 5 | `05_measurement.ipynb` | Measuring in other bases, shots vs statevector, expectation values |
| 6 | `06_bell_states.ipynb` | The four Bell states, with ZZ and XX measurements |


### Week 2: Entanglement and protocols
| Day | Notebook | What it covers |
|---|---|---|
| 8 | `08_ghz_state.ipynb` | GHZ state, 3-qubit hand calculation, ⟨ZZ⟩ and ⟨XX⟩ correlations in Pauli notation |
| 9 | `09_superdense_coding.ipynb` | Sending 2 classical bits with 1 qubit and a shared Bell pair |
| 10 | `10_quantum_teleportation.ipynb` | Sending an unknown qubit using a Bell pair and 2 classical bits |

## Main takeaways so far
- Bell states are fixed by their ZZ and XX signs. X on one qubit flips the ZZ sign and Z flips the XX sign, because XZ = −ZX.
- CNOT followed by H converts between the Bell basis and the computational basis.
- Superdense coding and teleportation both use this: one spends a Bell pair to send 2 bits, the other spends a Bell pair and 2 bits to send a qubit.
- Qiskit prints bitstrings as `q1 q0`, so measurement wiring and reading results need care.

## Running the notebooks
```
pip install qiskit qiskit-aer matplotlib pylatexenc
```
Open any notebook in Jupyter, VS Code or Colab and run all cells top to bottom. Saved outputs are included so they also render on GitHub.

## Notes
These are learning notes, not a library. Hand calculations were worked out first, then checked in code.

## Roadmap

### Famous algorithms
- [ ] Deutsch-Jozsa: first example of a quantum speedup, using phase kickback
- [ ] Bernstein-Vazirani: finding a hidden bit string in one query
- [ ] Simon's algorithm: an exponential speedup that leads towards Shor
- [ ] Grover's search: amplitude amplification, with the optimal number of iterations
- [ ] Quantum Fourier transform
- [ ] Quantum phase estimation
- [ ] Shor's algorithm: factoring a small number such as 15

### Quantum error correction
- [ ] Bit-flip repetition code: 3 qubits, syndrome measurement, correction
- [ ] Phase-flip code: the same idea in the Hadamard basis
- [ ] Shor's 9-qubit code: correcting both error types together
- [ ] Stabiliser formalism: the ZZ and XX sign idea from the Bell state work, generalised
- [ ] Steane [[7,1,3]] code
- [ ] Surface code overview: reading and a small simulation if time allows
- [ ] Simulating noise and checking logical error rates against physical error rates

## Sources

The main content follows:
- **IBM Quantum Learning** (IBM's online courses on quantum information and Qiskit)
- **Nielsen & Chuang**, *Quantum Computation and Quantum Information*

Hand calculations were worked through myself, then checked with Qiskit statevector and shot-based simulations.