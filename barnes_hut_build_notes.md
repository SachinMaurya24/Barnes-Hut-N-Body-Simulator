# Barnes-Hut N-Body Simulator — Handwritten Build Notes Blueprint

> **Ink Legend (for copying onto A4 / dot-grid paper):**
> - **Black Ink:** Main titles, boxes, equations, and diagrams.
> - **Accent Ink (Blue or Red):** Anything marked **[Accent]**—arrows, margin notes, circled sweet spots, and key takeaways.
> - Fill in all `[bracketed]` values with the exact numbers from your C++ simulation.

---

## Page 1: The Core Idea (Quadtree & Opening Angle)

**Title:** `BARNES-HUT N-BODY SIMULATOR — BUILD NOTES (1/4)`  
**Subtitle:** Cutting Gravity from $O(N^2)$ to $O(N \log N)$

### Diagram 1 (Top Left): Spatial Subdivision
Draw a large square with 8–10 dots (clustered more densely in one corner). Subdivide any quadrant containing more than 1 dot until every particle sits in its own box.

```text
+---------------+---------------+
|               |       | *     |
|       NW      |   NE  +---+---+
|               |       | * | * |
+---------------+-------+---+---+
|       |       |               |
|   *   |       |               |
+-------+  SW   |       SE      |
|       |   *   |               |
|       |       |       *       |
+-------+-------+---------------+
```

- **[Accent margin note with arrow to NW]:** *Empty quadrants aren't subdivided.*

### Diagram 2 (Top Right): Matching Quadtree
Draw the tree hierarchy matching the boxes on the left.

```mermaid
graph TD
    Root["Root (M, x_cm, y_cm)"] --> NW["NW (Empty)"]
    Root --> NE["NE (M, x_cm, y_cm)"]
    Root --> SW["SW (M, x_cm, y_cm)"]
    Root --> SE["SE (Particle)"]
    NE --> NE1["*"]
    NE --> NE2["*"]
    NE --> NE3["*"]
    SW --> SW1["*"]
    SW --> SW2["*"]
```

- **[Accent margin note]:** *Internal nodes store total mass + center of mass of everything inside.*

### Diagram 3 & Math (Bottom Half): The Approximation Rule

```text
                         +-------+
                         | *   * |
    p (*) - - - - - - - -|---o   |  s (box width)
              d          |  *  * |
                         +-------+
                             ^
                        Center of Mass
                       (M, x_cm, y_cm)
```

$$\vec{R}_{\text{cm}} = \frac{1}{M} \sum m_i \vec{r}_i \qquad \qquad \frac{s}{d} < \theta$$

**Boxed Decision Rule:**
- If $s / d < \theta$: treat entire box as **1 particle** *(fast)*
- Else: recurse into child quadrants

> **[Accent Box — Bottom Punchline]:**  
> At $N = 10,000$: $10^8$ pair checks (Brute Force) $\to$ $\approx 1.3 \times 10^5$ ops (Barnes-Hut)

---

## Page 2: Physics & Numerical Stability

**Title:** `PHYSICS & TIME INTEGRATION (2/4)`

### Section A (Top): Softened Newtonian Gravity

$$\vec{a}_i = G \sum_{j \neq i} \frac{m_j (\vec{r}_j - \vec{r}_i)}{\left(|\vec{r}_j - \vec{r}_i|^2 + \epsilon^2\right)^{3/2}}$$

- **[Accent arrow pointing to $\epsilon^2$]:** *Softening parameter — prevents force from blowing up to $\infty$ on close flybys.*
- **Margin note:** Used: $\epsilon = \text{[your value]}$, $G = \text{[your value]}$

### Section B (Middle): Time Integrator (Velocity Verlet / Leapfrog)
*(If you used Semi-Implicit Euler instead, swap these 4 lines for your exact update equations.)*

1. $\vec{v}\left(t + \frac{\Delta t}{2}\right) = \vec{v}(t) + \frac{1}{2}\vec{a}(t)\Delta t$ *(Half-kick)*
2. $\vec{r}(t + \Delta t) = \vec{r}(t) + \vec{v}\left(t + \frac{\Delta t}{2}\right)\Delta t$ *(Drift)*
3. Rebuild Quadtree $\to$ compute new $\vec{a}(t + \Delta t)$
4. $\vec{v}(t + \Delta t) = \vec{v}\left(t + \frac{\Delta t}{2}\right) + \frac{1}{2}\vec{a}(t + \Delta t)\Delta t$ *(Half-kick)*

```text
  +-------------+     +---------+     +------------------+     +-------------+
  |  Half-Kick  | --> |  Drift  | --> | Rebuild Quadtree | --> |  Half-Kick  |
  | v(t + dt/2) |     | r(t+dt) |     |  & Force a(t+dt) |     |   v(t+dt)   |
  +-------------+     +---------+     +------------------+     +-------------+
         ^                                                            |
         +---------------------- Next Timestep -----------------------+
```

- **[Accent margin note beside the steps]:** *Why not basic Euler? It leaks energy every step $\to$ orbits spiral outward and break.*

### Section C (Bottom): Validation Check

$$E_{\text{total}} = \sum \frac{1}{2} m_i v_i^2 - \sum_{i < j} \frac{G m_i m_j}{\sqrt{r_{ij}^2 + \epsilon^2}}$$

- **[Accent note]:** *Sanity check: if relative energy drift explodes, $\Delta t$ is too large or $\theta$ is too loose.*

---

## Page 3: System Architecture & Real Bugs

**Title:** `PIPELINE & ENGINEERING TRADE-OFFS (3/4)`

### Diagram (Top Half): Left-to-Right Pipeline

```mermaid
flowchart LR
    A["C++20 Sim Core<br/>CLI args (N, theta, dt)<br/>Compiled -O3"] --> B["CSV Snapshots<br/>Sampled every k steps"]
    B --> C["Python Plots<br/>Matplotlib frame render"]
    C --> D["FFmpeg .mp4<br/>30/60 fps merger video"]
```

```text
+--------------------+      +-------------------+      +-------------------+      +-------------------+
|   C++20 Sim Core   | ---> |   CSV Snapshots   | ---> |   Python Plots    | ---> |    FFmpeg .mp4    |
+--------------------+      +-------------------+      +-------------------+      +-------------------+
 - CLI args (N,th,dt)        - Sampled every            - Matplotlib frame         - [30/60] fps
 - Compiled -O3                [k] steps                  render                     merger video
```

### Bottom Left Box: Bugs I Actually Hit
*(Keep the ones you really ran into and swap any that don't match your build)*

- **Escaping particles:** Fast stars flying outside the root box broke tree insertion $\to$ *Fix: recompute dynamic bounding box every step.*
- **Overlapping particles:** Two bodies at the same $(x, y)$ caused infinite subdivision $\to$ *Fix: min node size / max depth guard.*
- **Disk I/O bottleneck:** Dumping CSV every frame was slower than the physics $\to$ *Fix: write snapshots every $k$ steps.*

### Bottom Right Box: The $\theta$ Trade-off
- $\theta = 0.0$ $\to$ Exact $O(N^2)$ (too slow)
- **[Accent Circle]** $\theta = 0.5$ $\to$ Sweet spot: clean spiral arms + fast runtime
- $\theta > 1.0$ $\to$ Fast, but noticeable force errors

---

## Page 4: Benchmarks & What's Next

**Title:** `BENCHMARKS & NEXT STEPS (4/4)`

### Diagram (Top Half): Hand-Drawn Scaling Graph
Draw clean X and Y axes and plot your real measured timings.

```text
Time / Step (ms)
  ^
  |                                              /  [Accent] Brute Force O(N^2)
  |                                            /
  |                                         /
  |                                      /
  |                                   /
  |                                /
  |                             /
  |                          /
  |                       /
  |                  . '  <-- Circle Crossover: N ~ [your N]
  |             . '             _ - - - - - - - -   [Black] Barnes-Hut O(N log N)
  |        . '          _ - - '                             (theta = 0.5)
  |   . '       _ - - '
  +--------------------------------------------------> Particles (N)
     500       1k       2k       5k       10k
```

### Table (Middle): Measured Numbers
Fill in 3–4 real runs from your machine:

| $N$ | Brute Force | Barnes-Hut | Speedup |
| :--- | :--- | :--- | :--- |
| `[500]` | `[x] ms` | `[y] ms` | `[z]`$\times$ |
| `[2,000]` | `[x] ms` | `[y] ms` | `[z]`$\times$ |
| `[10,000]` | `[x] ms` | `[y] ms` | `[z]`$\times$ |

*Tiny note under table:* `Tested on [your CPU], Apple Clang -O3, theta = [0.5]`

### Bottom Section: What I'd Optimize in v2
1. **Flat memory arena:** Store tree nodes in a contiguous `std::vector` instead of heap pointers to cut CPU cache misses.
2. **Multithreading:** Parallelize the force-calculation loop across cores (forces per particle are independent).
3. **Binary output:** Replace CSV snapshots with raw binary dumps to eliminate file I/O overhead.

---

## Quick Photo & Posting Checklist
- [ ] Blank A4 printer paper or dot-grid paper (no heavy lined notebook paper).
- [ ] Two ink colors max (black + one accent color).
- [ ] Flat overhead photo in natural window daylight (no hand shadows).
- [ ] Scan/crop in **Original/Color** mode so the paper stays crisp and authentic.