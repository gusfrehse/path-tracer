# Path Tracer

### Final-year thesis: a physically based offline path tracer in Rust

<p align="center">
  <img src="slides/complete64spp1000x1000/output.png" width="640" alt="Path traced scene with three spheres rendered using Multiple Importance Sampling">
</p>

## Overview

This repository contains the code, thesis and presentation slides for my
Bachelor's thesis in Computer Science at the Federal University of Paraná
(UFPR), advised by André Guedes.

The project is an offline, physically based path tracer that solves the
rendering equation through Monte Carlo integration. Starting from a basic ray
tracer built on *Ray Tracing in One Weekend*, I implemented two complementary
sampling strategies, BRDF sampling and direct light sampling (Next Event
Estimation), and combined them using Multiple Importance Sampling (MIS) with
Veach's power heuristic. The thesis derives the MIS weights for complete light
paths and evaluates the variance reduction against each strategy used in
isolation.

The renderer is intentionally small and self-contained: no GPU, no external
scene format, and no third-party rendering engine. Its only dependencies are
`image` and `rand`.

## Build and run

Requires a Rust toolchain. The thesis was developed with Rust 1.96.

```bash
cd code
cargo run --release
```

The renderer writes three files to the working directory:

| File | Contents |
|---|---|
| `output.png` | Final path-traced image (gamma corrected) |
| `variance.png` | Per-pixel empirical variance of the estimator |
| `mis_viz.png` | Visualization of the dominant sampling strategy per pixel |

The scene, camera, resolution and sample count are configured in
`code/src/main.rs` (`three_ball_scene`, `Camera::new`, `output_width`,
`samples_per_pixel`). The default is a 1000x1000 render at 64 samples per pixel.
Rendering is single-threaded, so expect an offline render rather than an
interactive one.

## Results

All images below are 1000x1000 at 64 samples per pixel, rendered with the same
scene and the same sample budget. Only the enabled sampling contributions
change.

### Sampling strategies

For each strategy, the first image is the rendered radiance and the second is
the per-pixel variance map.

| BRDF sampling only | Light sampling only (NEE) | MIS (BRDF + NEE) |
|:---:|:---:|:---:|
| <img src="slides/complete64spp1000x1000onlybrdf/output.png" width="250"> | <img src="slides/complete64spp1000x1000onlynee/output.png" width="250"> | <img src="slides/complete64spp1000x1000/output.png" width="250"> |
| <img src="slides/complete64spp1000x1000onlybrdf/variance.png" width="250"> | <img src="slides/complete64spp1000x1000onlynee/variance.png" width="250"> | <img src="slides/complete64spp1000x1000/variance.png" width="250"> |

- BRDF only misses most of the small light's contribution, since hitting it by
  chance is unlikely. The image is therefore darker and noisier.
- NEE only captures the small light well but is noisy on the glossy blue
  sphere, because light samples rarely fall inside its specular lobe.
- MIS combines the strengths of both and is visibly cleaner at the same cost.
  The remaining noise on the red diffuse sphere comes from both strategies
  being weak there, a known limitation discussed in the thesis.

### Lighting configurations

Each column shows the rendered image followed by its sampling strategy
visualization. In the visualization, red means light sampling, blue means BRDF
sampling, and green means no MIS (delta reflection or a direct camera-to-light
hit).

| Small light | Large sky light | Both lights (thesis scene) |
|:---:|:---:|:---:|
| <img src="slides/smalllight64spp1000x1000/output.png" width="250"> | <img src="slides/skylight64spp1000x1000/output.png" width="250"> | <img src="slides/complete64spp1000x1000/output.png" width="250"> |
| <img src="slides/smalllight64spp1000x1000/mis_viz.png" width="250"> | <img src="slides/skylight64spp1000x1000/mis_viz.png" width="250"> | <img src="slides/complete64spp1000x1000/mis_viz.png" width="250"> |

- With a small light, almost everything is sampled through NEE.
- With a large sky light, BRDF sampling dominates because nearly every path
  eventually hits the sky.
- With both lights, the map shows a natural mixture of the two strategies,
  which is exactly what MIS is designed to do.

## Method

Light transport is described by Kajiya's rendering equation:

$$
L(x,\omega_o) = L_e(x,\omega_o) + \int_{\mathcal{H}} L(\gamma(x,\omega_i),-\omega_i)\,
f_s(x,\omega_i \rightarrow \omega_o)\,|\cos\theta|\,d\sigma_x(\omega_i)
$$

The equation is recursive and has no closed-form solution for arbitrary scenes,
so it is estimated with Monte Carlo:

$$
I \approx \frac{1}{N}\sum_{i=1}^{N}\frac{f(X_i)}{p(X_i)}
$$

Choosing a probability distribution $p$ that resembles $f$ is called importance
sampling, and it is what keeps variance and noise low. This project uses two
complementary strategies:

| Strategy | What it does | Effective for | Weak for |
|---|---|---|---|
| BRDF sampling | Samples the next ray direction from the surface's BRDF | Glossy and mirror materials, large lights, sky lighting | Small, bright lights (rarely hit) |
| Light sampling (NEE) | Picks a point on a light and traces a shadow ray to it | Diffuse surfaces, small bright lights | Sharp specular lobes (samples rarely match them) |

MIS combines $n$ sampling techniques with per-sample weights:

$$
I = \sum_{i=1}^{n} w_i(X_i)\,\frac{f(X_i)}{p_i(X_i)},
\qquad
w_i(x) = \frac{p_i(x)^\beta}{\sum_j p_j(x)^\beta}
$$

This project uses the power heuristic with $\beta = 2$. A sample receives a
high weight when the technique that produced it is the one most likely to
produce that sample. The estimator remains unbiased while having lower variance
than either strategy alone.

In the implementation, each path vertex can close a path either by hitting a
light through BRDF sampling or by explicitly sampling a light. The weights are
derived for the full path:

$$
w_{k,T}(\bar{x}) =
\frac{p_T(x_k \mid x_{k-1})^2}
     {p_B(x_k \mid x_{k-1})^2 + p_L(x_k \mid x_{k-1})^2},
\qquad T \in \{B, L\}
$$

Delta BRDFs (perfect mirrors) and direct camera-to-light hits are handled
specially, since only one technique can generate those paths.

## Implementation notes

- Language: Rust, `f64` throughout, with RGB radiance stored as `Vec3`.
- Estimator: iterative path loop with a single `throughput` term. No vertex
  list is kept, so memory use is constant per path.
- Termination: Russian roulette after 3 bounces, with a survival probability
  clamped to 0.95. This keeps the estimator unbiased.
- Variance: computed online with Welford's algorithm to avoid catastrophic
  cancellation from subtracting two nearly equal means.
- Materials: Lambertian diffuse, perfect mirror (delta BRDF), Phong glossy
  (mixture of diffuse and cosine-power specular lobes), and diffuse area light.
- Lights: uniform selection over all light spheres, with area-to-solid-angle
  PDF conversion for MIS.
- Camera: pinhole model with optional thin-lens depth of field (`aperture`).
- Release profile: fat LTO, one codegen unit and `panic = "abort"` for faster
  renders.
- Determinism: a fixed-seed global RNG makes renders reproducible.

## Project structure

```
.
├── code/                 # Rust renderer
│   └── src/
│       ├── main.rs       # Entry point, scene, main loop, path estimator L
│       ├── camera.rs     # Thin-lens camera and primary ray generation
│       ├── hittable.rs   # Hittable trait, hit records, object list
│       ├── sphere.rs     # Sphere intersection and area sampling
│       ├── ray.rs        # Ray type
│       ├── material.rs   # BRDF trait + Lambertian, Phong, Mirror, DiffuseLight
│       ├── light_sampler.rs # Uniform light selection and point sampling
│       ├── vec3.rs       # Vec3 / Color / Point3 math
│       └── utils.rs      # RNG, sampling helpers, reflection/refraction
├── text/                 # LaTeX thesis (Portuguese) and compiled PDF
├── slides/               # Beamer presentation and result images
├── tcc.zip               # Archived submission package
└── LICENSE
```

## Thesis and slides

- Thesis (PDF, Portuguese): [`text/main.pdf`](text/main.pdf)
- Defense slides (PDF, Portuguese): [`slides/main.pdf`](slides/main.pdf)
- Thesis title: *Formulação e Implementação da Amostragem de Importância
  Múltipla em um Path Tracer*
- English title: *Formulation and Implementation of Multiple Importance
  Sampling in a Path Tracer*

The thesis covers the rendering equation, Monte Carlo integration, importance
sampling, the path-integral formulation, the full MIS weight derivation, the
implementation, and the variance analysis summarized above.

## References

- James T. Kajiya. *The Rendering Equation.* SIGGRAPH 1986.
  [doi:10.1145/15922.15902](https://doi.org/10.1145/15922.15902)
- Eric Veach and Leonidas J. Guibas. *Optimally Combining Sampling Techniques
  for Monte Carlo Rendering.* SIGGRAPH 1995.
  [doi:10.1145/218380.218498](https://doi.org/10.1145/218380.218498)
- Eric Veach. *Robust Monte Carlo Methods for Light Transport Simulation.*
  PhD thesis, Stanford University, 1997.
- James Arvo and David Kirk. *Particle Transport and Image Synthesis.*
  SIGGRAPH 1990. [doi:10.1145/97879.97886](https://doi.org/10.1145/97879.97886)
- Peter Shirley, Trevor David Black and Steve Hollasch.
  *Ray Tracing in One Weekend.* 2025.
  [raytracing.github.io](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
- B. P. Welford. *Note on a Method for Calculating Corrected Sums of Squares and
  Products.* Technometrics, 1962.

## License

MIT. See [LICENSE](LICENSE).
