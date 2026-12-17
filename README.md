# Transport Equations and Fluid Dynamics

**[Read the lecture notes (PDF)](./Transport%20Equations%20and%20Fluid%20Dynamics.pdf)** · [LaTeX source](./Transport%20Equations%20and%20Fluid%20Dynamics.tex)

These notes are based on Dimitri Cobb’s lectures at the University of Bonn in the summer semester of 2025 (V5B1, Advanced Topics in Analysis and PDEs). I compiled and edited them from my handwritten notes. Any errors or typos are my own.

The notes begin with characteristics and the transport of particles, then turn to weak solutions, numerical schemes and the planar Euler equations. Later chapters cover DiPerna–Lions theory, Stokes transport and the use of Littlewood–Paley analysis to study transport in Besov spaces.

## Building the PDF

Run pdfLaTeX three times from the repository root with `assets/cover.jpg` in place. The bibliography is included in the TeX file.

```sh
pdflatex "Transport Equations and Fluid Dynamics.tex"
pdflatex "Transport Equations and Fluid Dynamics.tex"
pdflatex "Transport Equations and Fluid Dynamics.tex"
```
