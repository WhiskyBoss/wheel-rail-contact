# 輪軌接觸力學 Wheel–Rail Contact

Single-file, zero-dependency interactive simulator (zh-Hant UI).

- Hertz contact ellipse solved numerically via complete elliptic
  integrals (AGM + quadrature): semi-axes a/b, area, peak/mean pressure.
- Kalker linear creep forces (coefficient table interpolation in a/b)
  with tanh friction saturation at μN; spin moment.
- Hunting: Klingel wavelength `λ = 2π√(r0·e/γ)` and wheelset
  lateral/yaw stability from state-matrix eigenvalues
  (Faddeeva–LeVerrier + Durand–Kerner), critical-speed bisection,
  RK4 perturbation response.

Open `index.html` in any browser. Linearised teaching model — not for
vehicle-dynamics design or critical-speed certification.
