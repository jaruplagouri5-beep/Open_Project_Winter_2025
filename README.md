# Hardware-Aware Scalable Neural Quantum State Tomography

## Abstract

Quantum State Tomography (QST) reconstructs the density matrix of a quantum system from measurement statistics. Traditional methods scale exponentially with qubit count, making them impractical for larger systems.

This project presents a **hardware-aware neural-network–based framework** for quantum state reconstruction integrating:

- Physics-constrained density matrix parameterization
- Multi-Layer Perceptron (MLP) optimized for hardware
- Post-training Int8 quantization
- Verilog-based MAC unit simulation
- Scalability benchmarking from 2 to 6 qubits

The system achieves high-fidelity reconstruction with deterministic latency while demonstrating fundamental exponential scaling limits.

---

# 1. Problem Statement

For an N-qubit system, the quantum state is represented by a density matrix:

\[
\rho \in \mathbb{C}^{2^N \times 2^N}
\]

A valid density matrix must satisfy:

- Hermitian: \( \rho = \rho^\dagger \)
- Positive Semi-Definite: \( \rho \ge 0 \)
- Unit Trace: \( \mathrm{Tr}(\rho) = 1 \)

Full Pauli tomography requires:

\[
4^N
\]

measurement settings, leading to exponential growth in both computation and data collection.

**Objective:**  
Design a neural-network–based QST system that guarantees physical validity while remaining deployable on hardware accelerators.

---

# 2. Methodology

## 2.1 Input Representation

For 2 qubits, the model receives 16 expectation values:

\[
\{I, X, Y, Z\} \otimes \{I, X, Y, Z\}
\]

For general N qubits:

\[
\text{Input dimension} = 4^N
\]

---

## 2.2 Neural Architecture

Model Type: Multi-Layer Perceptron (MLP)

### Base Architecture (2-qubit case)

- Input Layer: 16 neurons
- Hidden Layer 1: 64 neurons + ReLU
- Hidden Layer 2: 128 neurons + ReLU
- Output Layer: Parameters of lower-triangular matrix \( L \)

### Why MLP?

- Deterministic computation graph
- Efficient matrix–vector multiplications
- Direct mapping to hardware MAC units
- Predictable inference latency

---

# 3. Physics-Constrained Reconstruction

To guarantee physical validity, the network predicts a lower-triangular matrix \( L \).

The density matrix is reconstructed as:

\[
\rho = \frac{L L^\dagger}{\mathrm{Tr}(L L^\dagger)}
\]

This ensures:

- Positive semi-definiteness
- Hermiticity
- Unit trace

Thus, every neural output is a valid quantum state.

---

# 4. Evaluation Metrics

## Fidelity

\[
F(\rho, \hat{\rho}) =
\left( \mathrm{Tr}\sqrt{\sqrt{\rho}\,\hat{\rho}\,\sqrt{\rho}} \right)^2
\]

Measures similarity between true state \( \rho \) and reconstructed state \( \hat{\rho} \).

---

## Trace Distance

\[
T(\rho, \hat{\rho}) =
\frac{1}{2} \mathrm{Tr} \left| \rho - \hat{\rho} \right|
\]

Measures reconstruction error.

---

# 5. Experimental Results (2 Qubits)

## Software Model Performance

| Metric | Value | Target |
|--------|--------|--------|
| Mean Fidelity | 0.9754 | > 0.90 |
| Trace Distance | 0.0819 | < 0.10 |
| Inference Latency | 0.26 ms/state | — |

## Hardware-Optimized Model Performance

| Metric | Value |
|--------|--------|
| Mean Fidelity | 0.9774 |
| Trace Distance | 0.0799 |
| Inference Latency | 0.52 ms/state |

Quantization preserves accuracy with minimal latency increase.

---

# 6. Hardware-Centric Optimization

## 6.1 Post-Training Quantization

- Float32 → Int8 conversion
- ~66% model size reduction

| Model Version | Size | Precision |
|---------------|------|-----------|
| Original | 55.61 KB | Float32 |
| Quantized | 18.81 KB | Int8 |

---

## 6.2 Verilog Hardware Simulation

An Int8 Multiply–Accumulate (MAC) neuron was implemented and simulated:

- `src/mlp_hardware.v`
- `src/testbench.v`

Simulation steps:

```
iverilog -o outputs/hardware_sim src/mlp_hardware.v src/testbench.v
vvp outputs/hardware_sim
```

Generated:

```
outputs/simulation.vcd
```

This validates:

- Correct fixed-point arithmetic
- Deterministic switching behavior
- Hardware feasibility

---

# 7. Scalability Study (2 → 6 Qubits)

## 7.1 Parameter Explosion

Input dimension scales as:

\[
4^N
\]

For N = 6:

\[
4^6 = 4096
\]

Model parameters and memory requirements increase exponentially.

---

## 7.2 Runtime Growth

Inference latency increases with qubit count:

- Negligible for N = 2
- Significant slowdown observed at N = 6

---

## 7.3 Measurement Bottleneck

Full Pauli tomography requires:

\[
4^N
\]

For N > 10:

\[
4^{10} = 1,048,576
\]

This exceeds practical experimental limits.

---

# 8. Ablation Study: Network Depth

Depth varied from 1 to 16 layers.

Findings:

- Latency increases linearly with depth
- Fidelity improvement beyond 2–4 layers is negligible
- 16-layer models are ~3× slower

Conclusion:  
Shallow networks are optimal for density matrix reconstruction.

---

# 9. Serialization Strategy

Hybrid checkpointing approach:

- `pickle` → metadata/configuration
- `torch.save` → neural network weights

Ensures:

- Reproducibility
- Efficient storage
- Compatibility with PyTorch standards

---

# 10. Fundamental Limitations

Despite strong performance for small systems, full neural QST is fundamentally limited by:

- Exponential input scaling
- Exponential measurement requirements
- Memory growth with Hilbert space dimension

These are physics-imposed constraints.

---

# 11. Future Directions

## Classical Shadows

- Reduce sample complexity from \( O(4^N) \) to polynomial
- Neural networks process compressed measurement snapshots

## Mutually Unbiased Bases (MUBs)

- Reduce measurement redundancy
- Partially mitigate exponential scaling

## Real Hardware Deployment

Future validation on:

- Superconducting platforms (Qiskit)
- Rigetti systems

Robustness testing against:

- Readout errors
- Coherent drift
- Gate noise

---

# 12. Project Structure

```
OPEN_PROJECT_PAAC/

│── data/
│── models/
│── notebooks/
│── src/
│── results/
│── README.md
│── requirements.txt
```

---

# 13. Conclusion

This project presents a complete hardware-aware neural quantum state tomography pipeline integrating:

- Physics-constrained reconstruction
- Deterministic MLP architecture
- Int8 quantization
- Verilog MAC validation
- Scalability benchmarking (2–6 qubits)

High-fidelity reconstruction is achievable for small systems, but exponential scaling fundamentally limits full neural tomography for larger quantum states.

Scalable alternatives such as Classical Shadows are essential for future quantum computing systems.

---

---

# Appendix: Formal Results Summary

This section summarizes the final reconstruction performance using formal mathematical notation.

Let:

- $\rho$ be the true density matrix  
- $\hat{\rho}$ be the reconstructed density matrix  
- $N$ be the number of evaluation samples  

---

## Average Fidelity

The reconstruction accuracy is measured using fidelity:

$$
F(\rho, \hat{\rho}) =
\left(
\mathrm{Tr}
\sqrt{
\sqrt{\rho}
\hat{\rho}
\sqrt{\rho}
}
\right)^2
$$

The average fidelity over $N$ samples is:

$$
\bar{F}
=
\frac{1}{N}
\sum_{i=1}^{N}
F(\rho_i, \hat{\rho}_i)
$$

For the hardware-optimized 2-qubit model:

$$
\bar{F} = 0.9774
$$

---

## Average Trace Distance

The reconstruction error is measured using trace distance:

$$
T(\rho, \hat{\rho})
=
\frac{1}{2}
\mathrm{Tr}
\left|
\rho - \hat{\rho}
\right|
$$

The average trace distance is:

$$
\bar{T}
=
\frac{1}{N}
\sum_{i=1}^{N}
T(\rho_i, \hat{\rho}_i)
$$

Observed value:

$$
\bar{T} = 0.0799
$$

---

## Inference Runtime

Let $t_{\text{inf}}$ denote the average inference time per quantum state.

$$
t_{\text{inf}} = 0.52 \text{ ms/state}
$$

---

## Compact Mathematical Summary

$$
\bar{F} = 0.9774
$$

$$
\bar{T} = 0.0799
$$

$$
t_{\text{inf}} = 0.52 \text{ ms/state}
$$

---

These results demonstrate high reconstruction fidelity, low error, and deterministic latency suitable for hardware deployment.
