# Magrathean Universe

Generate your own universes!

Universes are consisted of spheres and subspaces.
Spheres are physical spheres that can be thought as planets, stars, and moons.
Subspaces are spherical areas that spheres and subspaces can be allocated in.
In a given subspace, spheres/subspaces are allocated in orbits center out.

## Terminals

```
( -> begin subspace
) -> close subspace
S -> sphere
+ -> increase sphere size
- -> decrease sphere size
[ -> begin illuminated spheres
] -> end illuminated spheres
```

## Configuration

In the configuration file, specify the number of iterations in the first line.
Specify the starting string in the second line.
Specify further rules in the rest of the lines.

```
3
U
U  : U(G) | (G)
G  : +[S]G'
G' : G'(S')
S  : S(S')
```

## Example

Given the above grammar:

### Iteration 1 : U

### Iteration 2 : U(G)

## Questions?



