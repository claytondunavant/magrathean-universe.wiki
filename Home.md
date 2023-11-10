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
U  : U(G)
G  : +[S]G'
G' : G'S
```

## Example

Given the above grammar:

```
Iteration 1 : U
Iteration 2 : U(G)
Iteration 3 : U(G)(+[S]G')
Iteration 4 : U(G)(+[S]G')(+[S]G'S)
```

Drop the empty subspaces and non-terminals

```
(+[S])(+[S]S)
```

You are left with an illuminated sphere at the center of the universe and a system orbiting that illuminated sphere consisting of an illuminated sphere at the center and a non-illuminated sphere orbiting it.
A planet orbiting a star, with that system orbiting another star.

## Questions?



