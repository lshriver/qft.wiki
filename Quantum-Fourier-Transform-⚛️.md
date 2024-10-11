The quantum Fourier transform acts on a quantum state

$$\ket{x}=\sum_{i=0}^{N-1}{x_i\ket{i}}$$

and maps it to a quantum state 

$$\ket{y}=\sum_{i=0}^{N-1}{y_i\ket{i}}$$

according to

$$y_k = \frac{1}{\sqrt{N}}\sum_{n=0}^{N-1}{x_n\omega_N^{nk}}, \quad k=0, 1, 2, \dots, N-1$$

Source: Wikipedia contributors. (2024, September 12). Quantum Fourier transform. In Wikipedia, The Free Encyclopedia. Retrieved from https://en.wikipedia.org/wiki/Quantum_Fourier_transform#External_links

# QFT as a quantum operator
Unitary matrix representation:

$$\begin{bmatrix}
1 & 1 & \dots & 1 \\
1 & e^\frac{t2\pi}{N} & \dots & e^\frac{t2\pi(N-1)}{N} \\
1 & e^\frac{t2\pi2}{N} & \dots & e^\frac{t2\pi2(N-1)}{N} \\
1 & e^\frac{t2\pi3}{N} & \dots & e^\frac{t2\pi3(N-1)}{N} \\
\vdots & \vdots & \cdots & \vdots \\
1 & e^\frac{t2\pi(N-1)}{N} & \dots & e^\frac{t2\pi(N-1)(N-1)}{N} \\
\end{bmatrix}$$

where $N$ is the number of qubits in the quantum state.


