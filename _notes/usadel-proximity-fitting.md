---
title: "Fitting proximity spectra with the Usadel equation"
date: 2026-12-02
summary: "How to model the tunnelling spectrum of a normal layer on a superconductor in the dirty limit, and what goes wrong in the fit."
---

**When to use it.** Put a normal layer N (thickness $$d_N$$) on a superconductor S and measure the density of states at the free surface of N with STM. If the mean free path $$\ell$$ is much shorter than the coherence length — the *diffusive* or *dirty* limit — the electrons' momentum direction is randomised quickly, and the superconducting correlations obey a diffusion-type equation for momentum-averaged Green's functions: the **Usadel equation**. (In the clean limit one needs the Eilenberger equation instead.)

**The equation.** Write the normal and anomalous Green's functions as $$G = \cos\theta$$ and $$F = \sin\theta$$, with a complex angle $$\theta(x, E)$$. For each energy $$E$$,

$$
\frac{\hbar D}{2}\,\frac{d^2\theta}{dx^2} + iE\sin\theta + \Delta(x)\cos\theta = 0 ,
$$

where $$D = v_F \ell / 3$$ is the diffusion constant. In N there is no pairing interaction, so $$\Delta = 0$$ there. The quantity the STM measures is

$$
\frac{N(E)}{N_0} = \operatorname{Re}\left[\cos\theta(E)\right] \quad \text{at the surface.}
$$

*Check:* deep in a bulk superconductor $$d^2\theta/dx^2 = 0$$, so $$\tan\theta = i\Delta/E$$ and $$\cos\theta = E/\sqrt{E^2 - \Delta^2}$$ — the BCS density of states.

**Boundary conditions.** Measure $$x$$ from the free surface ($$x = 0$$, where the tip is) to the N/S interface ($$x = d_N$$).

- Free surface: $$d\theta/dx = 0$$.
- Interface (Kupriyanov–Lukichev): $$\gamma_B\,\xi_N\,d\theta_N/dx = \sin(\theta_S - \theta_N)$$.

Here $$\xi_N = \sqrt{\hbar D_N / 2\pi k_B T_c}$$ and $$\gamma_B = R_B / (\rho_N \xi_N)$$ measures the interface resistance $$R_B$$ (times area) against the resistivity of N. $$\gamma_B = 0$$ is a perfect interface. If S is much "stronger" than N, one can take $$\theta_S$$ equal to its bulk BCS value (rigid boundary).

**What comes out.** The surface density of states has a *minigap* $$E_g$$ smaller than the gap $$\Delta_S$$ of S, a smeared peak above it, and a second feature near $$\Delta_S$$. $$E_g$$ shrinks when $$d_N/\xi_N$$ or $$\gamma_B$$ grows. For a thin N layer with a resistive interface, the result reduces to the McMillan tunnelling model.

**Fitting, step by step.**

1. Normalise $$dI/dV$$ by its value at bias well above $$\Delta_S$$.
2. On a fine energy grid (use $$E + i\eta$$ with a small $$\eta$$), solve the boundary-value problem for $$\theta(x)$$ — e.g. `scipy.integrate.solve_bvp` on the real and imaginary parts — and take $$\operatorname{Re}\cos\theta$$ at $$x = 0$$.
3. Broaden: convolve with $$-\partial f/\partial E$$ at the *electron* temperature, then with the lock-in modulation kernel.
4. Fit with least squares (`scipy.optimize.least_squares`) for $$\gamma_B$$ and $$d_N/\xi_N$$, keeping $$\Delta_S$$ fixed from a spectrum on bare S if you have one.

**Where it goes wrong.**

- $$\gamma_B$$ and $$d_N/\xi_N$$ are strongly correlated: many pairs give almost the same curve. Fix $$d_N$$ from AFM, or fit a thickness series together with one shared $$\gamma_B$$.
- Temperature and $$\eta$$ both broaden. Determine the electron temperature independently (e.g. from a BCS spectrum on bare S) instead of letting it float.
- $$\theta$$ changes fast near $$E_g$$ and $$\Delta_S$$: use a finer energy grid there, or the fit converges to grid artefacts.
- On a topological insulator the surface carries spin–momentum-locked states as well as bulk carriers; a single diffusive band is an approximation, and the fit parameters should be read with that in mind.

**Why not just a Dynes fit?** The Dynes formula $$N(E) = \operatorname{Re}\left[(E + i\Gamma)/\sqrt{(E + i\Gamma)^2 - \Delta^2}\right]$$ is a BCS curve with a phenomenological broadening $$\Gamma$$ and one energy scale. A proximity spectrum has two scales ($$E_g$$ and $$\Delta_S$$) and a different shape between them. Forcing a Dynes curve through it gives a $$\Delta$$ somewhere in between and a large $$\Gamma$$ that is not a quasiparticle lifetime.

*References:* K. D. Usadel, [Phys. Rev. Lett. 25, 507 (1970)](https://doi.org/10.1103/PhysRevLett.25.507); M. Yu. Kupriyanov and V. F. Lukichev, Sov. Phys. JETP 67, 1163 (1988); W. Belzig et al., Superlattices Microstruct. 25, 1251 (1999) (review); R. C. Dynes, V. Narayanamurti and J. P. Garno, [Phys. Rev. Lett. 41, 1509 (1978)](https://doi.org/10.1103/PhysRevLett.41.1509).
