---
title: "Andreev reflection and the BTK model"
date: 2026-12-02
summary: "What happens to an electron at a normal-metal/superconductor interface, and why an STM tip sees the density of states directly."
---

**The problem.** An electron in a normal metal (N) hits a superconductor (S) with an energy $$E$$ (measured from the Fermi level) smaller than the gap $$\Delta$$. There are no single-particle states in S at that energy, so the electron cannot simply enter.

**Andreev reflection.** The electron can still get through by pairing with a second electron from N and entering S as a Cooper pair. The missing electron leaves a *hole* behind, which travels back into N. One electron arrives and charge $$2e$$ is transferred, so for a perfectly clean interface the conductance below the gap is **twice** the normal-state conductance.

**The BTK model** (Blonder, Tinkham and Klapwijk, 1982) puts a delta-function barrier at the interface and describes its strength by one dimensionless number,

$$
Z = \frac{U}{\hbar v_F},
$$

where $$U$$ is the barrier height times its width and $$v_F$$ the Fermi velocity. An incoming electron is then either Andreev reflected (probability $$A$$), normally reflected ($$B$$) or transmitted. The current is

$$
I(V) \propto \int \left[ f(E - eV) - f(E) \right] \left[ 1 + A(E) - B(E) \right] \, dE ,
$$

with $$f$$ the Fermi function. The $$1 + A - B$$ factor counts charge: Andreev reflection adds one extra electron, normal reflection removes the one that came in.

Inside the gap ($$\lvert E \rvert < \Delta$$) nothing is transmitted, so $$B = 1 - A$$ and

$$
A(E) = \frac{\Delta^2}{E^2 + (\Delta^2 - E^2)(1 + 2Z^2)^2}.
$$

**The two limits.**

- $$Z = 0$$ (clean contact): $$A = 1$$ inside the gap, and $$dI/dV$$ is twice the normal value there. This is the point-contact Andreev reflection regime.
- $$Z \gg 1$$ (tunnel barrier): $$A \approx 0$$ and $$dI/dV$$ becomes proportional to the density of states of S, which for BCS is
  $$N_s(E) / N_n = \lvert E \rvert / \sqrt{E^2 - \Delta^2}$$ for $$\lvert E \rvert > \Delta$$ and zero inside the gap.

**Why this matters for STM.** The vacuum gap between tip and sample is an enormous barrier, so an STM is always deep in the $$Z \gg 1$$ limit. That is why STS measures the density of states directly, and why you do not see Andreev doubling in STM spectra.

**Temperature.** The Fermi functions smear every feature over roughly $$3.5\, k_B T$$. At an electron temperature of 0.8 K that is about 0.24 meV, not small compared with the gap of Nb (about 1.5 meV). So the measured coherence peaks are always broader and lower than the ideal BCS curve, even before any other broadening.

*Reference:* G. E. Blonder, M. Tinkham and T. M. Klapwijk, [Phys. Rev. B 25, 4515 (1982)](https://doi.org/10.1103/PhysRevB.25.4515).
