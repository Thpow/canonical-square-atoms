# Canonical Square Atoms

Canonical square atoms are algebraic atoms constructed so that squareness is explicit by algebra rather than inferred from quadratic-character evidence.

## Cubic construction

Let

```text
f(x)=x^3+p x^2+q x+r,   f(alpha)=0.
```

For a parameter `t`, choose

```text
u = p t - t^2/2 - (p^2-q)/2,
beta = u + t alpha + alpha^2.
```

Direct reduction modulo `f` gives

```text
beta^2 = A + B alpha
```

with no `alpha^2` coefficient. Thus, after clearing fixed denominators, the linear atom `a-b alpha` is an explicit square in the cubic field. Its modular image is likewise an explicit square at any modular root of `f`.

## Significance

This changes the squareness problem from search or character-based inference into construction. In principle it removes:

- algebraic square-root extraction;
- dependence on probabilistic quadratic-character columns;
- ambiguity about whether norm squareness implies element squareness.

## Main obstruction: height

The square atom’s integer relation value is controlled by coefficient expressions that grow quickly. The useful research problem is therefore not squareness but **smallness and smoothness**: find parameters for which the explicit-square atom also has a small smooth integer value.

## Exact height form

The construction can be reduced to finding small nonzero values of structured binary quartic or higher-dimensional quadratic forms. This is a clean arithmetic-geometry problem, but no subexponential supply theorem is currently known.

## Status

This is a genuine construction mechanism, not a complexity result. Toy examples validate the algebra. They do not validate relation supply, scalability, or any cryptographic consequence.

## Open problems

1. Minimize the height of the explicit-square atom family.
2. Construct congruence-compatible polynomials for arbitrary moduli.
3. Understand the distribution of small values of the associated quadratic forms.
4. Combine explicit squareness with controlled field units and class-group structure.

## Scope

No end-to-end factoring algorithm, RSA break, or real-target implementation is included.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms
