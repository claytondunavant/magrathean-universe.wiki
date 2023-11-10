# Magrathean Universe

Generate your own universes!

Universes are consisted.
Hey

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
G  : +[S] | G'
G' : G'(S')
S  : S(S')
```

## Example

## Questions?



