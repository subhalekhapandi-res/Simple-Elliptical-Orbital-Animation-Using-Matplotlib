# Simple-Elliptical-Orbital-Animation-Using-Matplotlib

A Jupyter Notebook for visualizing planetary orbits (2D/3D) and animating them using Matplotlib.

This notebook:
- Builds an approximate Solar System model (Mercury → Neptune) using orbital elements (semi-major axis, eccentricity, inclination, ascending node, argument of perihelion, mean anomaly).
- Solves Kepler's equation for true anomaly (simple Newton–Raphson solver).
- Plots 2D top-down elliptical orbits.
- Builds a 3D view of orbits using Matplotlib's `mplot3d`.
- Contains an animation section that animates planet positions along their orbits.
- Is intended for exploration, education and prototyping (not for high-precision astrodynamics).

---

## Notebook structure 

- Imports and constants
- Planetary data (names, semi-major axes, periods, eccentricities, inclinations, nodes, arguments, mean anomalies)
- Kepler solver: `solve_kepler(M_deg, e)`
- Orbital coordinate helpers:
  - 2D/3D orbit generation (parametric theta)
  - A function variant that returns a position for a given true/mean anomaly (used by the animation)
- 2D "top view" plotting (Matplotlib)
- 3D full-orbit plotting (Matplotlib `Axes3D`)
- Animation cells (Matplotlib `FuncAnimation`) to show moving planets

---

## Requirements

- Python 3.8+
- Jupyter / JupyterLab
- Required Python packages:
  - numpy
  - matplotlib
  - IPython (for `IPython.display.HTML` when embedding animations)
  -  ffmpeg or imagemagick — required if you want to save animations as MP4/GIF

Install with pip:

```bash
python -m pip install numpy matplotlib ipython jupyter
```

## How to run

1. Start Jupyter:

```bash
jupyter notebook
# or
jupyter lab
```

2. Open `orb_viz_matplotlib_ellip.ipynb`.

3. Run cells from top to bottom. The notebook expects cells to be executed in order because later cells reuse functions and variables defined earlier.

Notes:
- The 2D and 3D plotting cells create static Matplotlib figures (interactive backends like `%matplotlib notebook` or `%matplotlib widget` enhance interactivity).
- The animation cell uses Matplotlib's `FuncAnimation`. To display animations inside the notebook, the notebook uses `IPython.display.HTML` and embeds an HTML5 video (requires `ffmpeg` installed in the system or Matplotlib animation writer available).

---

## Key functions (quick reference)

- `solve_kepler(M_deg, e, tol=1e-6)`  
  Solve Kepler's equation (M -> E -> true anomaly ν). Input mean anomaly in degrees. Returns ν in radians.

- `orbital_coordinates(a, e, i_deg, Omega_deg, omega_deg, theta)`  
  Parametric orbit generator: returns (x,y,z) for a given array of `theta` (true anomaly or parametric angle).  
  There is also a notebook variant that returns current position for a single θ (useful for animation).

Usage example (from the notebook):

```python
x, y, z = orbital_coordinates(1.0, 0.017, 23.4, 0.0, 102.9, np.linspace(0, 2*np.pi, 500))
ax.plot(x, y, z)
```

---

## Tips & notes

- This notebook uses simplified two-body geometry with classical orbital elements and a Newton–Raphson Kepler solver. Planetary perturbations, coordinate epoch conversions, light-time corrections, and high-precision ephemeris are NOT included.
- Units: semi-major axis is in astronomical units (AU) in the example data. Plot scales are therefore "AU" and are not to scale for planet sizes (planets are plotted as markers).
- For larger scenes / more planets, set the axes limits to see the whole scene.
- The 3D plot uses Matplotlib's `Axes3D`. For interactive rotation in the notebook, use `%matplotlib notebook` or `%matplotlib widget` before plotting (requires Jupyter widgets).

---

- Figures too small/large:
  - Adjust figsize in `plt.figure(figsize=(width, height))` or `plt.subplots(figsize=(...))`.

- Cells error due to missing definitions:
  - Re-run earlier cells that define functions / variables (run all cells in order).

---

## Attribution & Data

Planet data (semi-major axes, eccentricities, periods, etc.) are approximate sample values included for demonstration. For precise ephemerides use JPL Horizons or another high-precision ephemeris provider.

---

## Auth

Feel free to copy, modify and use for educational purposes.

----
