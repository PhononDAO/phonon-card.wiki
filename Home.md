# Phonon JavaCard reference implementation

References:
- Hinchy https://hackmd.io/hSTAMhYuTWunsmhU_R0CVg
- Threat model https://hackmd.io/hHZ1Jdp6Qduh2bYA0-GEjA
- Nate https://hackmd.io/GFSY7G-kRQaqAmxLjQyQwQ


-----

- Abstract
- Introduction
- Glossary
- Use cases
- Assets
- Threats

## Abstract
Phonon is a system to pass around sole ownership of a keypair in a way that receiver is assured that the private key has not been used/revealed before. We accomplish this with the help of trusted secure elements enforcing protocol rules, possession of which (and authority over, in the form of cardholder verification, PIN or biometrics or ..)  defines the "sole ownership".