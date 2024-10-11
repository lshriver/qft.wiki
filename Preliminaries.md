# Two things we need to know:
1. A quantum mechanical particle is described by its wavefunction $\psi(x)$
   - $\psi(x)$ assigns a complex number to each point $x$ in space $\Rightarrow$ gives us information about the probability of measuring the particle at position $x$ within some small neighborhood $dx$

$$\mathbb{P}(x)=|\psi(x)|^2dx$$

2. The momentum operator $\bold{p}$ acts on $\psi(x)$ as follows

$$\bold{p}\psi(x)=\frac{\hbar}{i}\frac{d}{dx}\psi(x)$$ 

# Fourier Series $\Rightarrow$ gives $2\pi R$-periodic tilings
If $\psi(x)$ is periodic, we can write it as the sum of weighted sines and cosines (i.e., a **Fourier series**)

$$\psi(x)=\sum_n{A_n\cos{\bigg( \frac{nx}{R} \bigg)} + B_n\sin{\bigg(  \frac{nx}{R}  \bigg)}}$$


# Expanding $\psi(x)$ as the sum of Fourier modes $\psi_k$

$$\psi(x)=\sum_k{\psi_ke^{ikx}}$$ where $$k=\frac{n}{R}$$

- Each Fourier mode has definite momentum $p=\hbar k$

# Probability distribution for a particle's momentum:

$$\mathbb{P}(p=\hbar k) \propto |\psi_k |^2$$

Source: Schneider, E. [Physics with Elliot]. (2022, November 17). To Understand the Fourier Transform, Start From Quantum Mechanics [Video]. YouTube. [https://youtu.be/W8QZ-yxebFA?si=aeuA6rPuX7G_oejO](https://youtu.be/W8QZ-yxebFA?si=aeuA6rPuX7G_oejO)https://youtu.be/W8QZ-yxebFA?si=aeuA6rPuX7G_oejO