# Riemannian Topological Flow

A Python research project for experimenting with manifold geometry, continuous flows and topological summaries of point clouds.

## Modules

- `manifolds.py` — Poincaré-ball and spherical manifold operations.
- `adjoint_ode.py` — numerical ODE integration and a small neural vector-field example.
- `topological_flow.py` — evolves point clouds and compares their initial and final topological summaries.
- `persistence.py` — Vietoris–Rips filtration and persistence calculations.
- `landscapes.py` — persistence-landscape vectorisation.
- `diagnostics.py` and `tda_datasets.py` — distance calculations and synthetic examples.

## Tests

The repository includes unit tests for manifold operations, numerical flow and persistence-related calculations. Run them with:

```bash
pytest
```

## Scope and limitations

The project is a numerical research prototype. Its ODE and topology calculations are implemented for experimentation, but the repository does not establish a trained geometric-learning model, a formal guarantee about learned topology or a performance advantage over established libraries. The tests cover selected synthetic cases and should not be read as a complete mathematical validation.

No production deployment or benchmark claim is made.
