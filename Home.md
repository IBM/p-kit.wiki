## Main

* [Visualizing p-kit circuits](https://github.com/IBM/p-kit/wiki/Hypercube-plot)
* [Language models on p-kit](https://github.com/IBM/p-kit/wiki/p%E2%80%90kit-Language-Model-Project)
* [Probana](https://github.com/toncho11/probana) - a p-kit compatible probabilistic computer

## Resources:

1. [Not Classical, Not Quantum: Probabilistic Computing Carves Its Own Niche](https://www.allaboutcircuits.com/news/not-classical-or-quantumprobabilistic-computing-hopes-to-carve-its-own-niche)

Good introduction to p-bits. Talks about 3 hardware implementations:
- using [magneto-resistive random access memory](https://www.allaboutcircuits.com/news/how-stt-mrams-simplify-embedded-systems/) (MRAM)
- using [magnetic tunnel junctions](https://www.tms.org/pubs/journals/JOM/0006/Slaughter/Slaughter-0006.html)
- FPGA 

Conclusion: if engineers can create probabilistic computers with millions of p-bits, they can achieve competitive performance in tackling complex optimization and probabilistic-based, decision-making problems.

2. [The p-bit harnesses photonic randomness to explore a new computing frontier](https://spectrum.ieee.org/probabilistic-computing)

Proposes a hardware based probabilistic computer based on optical parametric oscillator (OPO).

3. [Hardware emulation of stochastic p-bits for invertible logic](https://www.nature.com/articles/s41598-017-11011-8)

The article describes a hardware implementation using Arduinos. It implements a 4 bit adder and a 4 bit multiplier. In inverted mode the inverter can be used as factorizer. Factoring is used in some popular cryptographic algorithms. Arduino Pro mini is used for each p-bit. Weight logic is implemented as an Arduino Mega and a DAC. First a 3 p-bit Boltzmann Machine is used to implement an AND gate. The AND gate is then used for the implementation of the 4 bit multiplier/factorizer. The adder is implemented using 48 p-bits and the multiplier with 46 p-bits. The article is a test on what can be achieved if a computer system can easily support many p-bits using a promising technology such as stochastic Magnetic Tunnel Junctions.

4. [I've heard of Quantum Computing, now what's
Probabilistic Computing?](https://www.purdue.edu/p-bit/blog.html)


5. [Waiting for Quantum Computing? Try Probabilistic Computing](https://spectrum.ieee.org/waiting-for-quantum-computing-try-probabilistic-computing)

6. [p-Bits for Probabilistic Spin Logic](https://arxiv.org/abs/1809.04028)