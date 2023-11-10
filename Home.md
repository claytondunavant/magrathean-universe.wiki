# Magrathean Universe

Generate your own 3D universes!

Universes are consisted of spheres and subspaces.
Spheres are physical spheres that can be thought as planets, stars, and moons.
Subspaces are spherical areas that spheres and subspaces can be allocated in.
In a given space, spheres/subspaces are allocated in orbits center out.
The first sphere/subspace is in the center of the space.
Subsequent spheres/subspaces iterate out in larger and larger orbits out from the center.
The size of these orbits are to where there are no collisions between spheres.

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

![image](https://github.com/claytondunavant/magrathean-universe/assets/34897527/712f95f7-0bbd-46c6-b66a-bec91559ad35)

_Dotted spheres are subspaces. 
Filled lines are orbits. 
Yellow colored spheres are illuminated spheres. 
Grey colored spheres are non-illuminated spheres (will be in 3D, not 2D)_

You are left with an illuminated sphere at the center of the universe and a system orbiting that illuminated sphere consisting of an illuminated sphere at the center and a non-illuminated sphere orbiting it.
A planet orbiting a star, with that system orbiting another star.

## Spheres

### Non-illuminated

Non-illuminated spheres are what can be thought of as planets and moons.

For a given non-illuminated sphere, it will be randomly assigned as a gassy, rocky, or forest sphere.
For each type, a random texture and color will be created mimicking what that sort of planet/moon would look like.
Normal mapping will also be used to create depth. 

Non-illuminated spheres will be lit by the closest illuminated sphere.

### Illuminated

Illuminated spheres will provide light in the universe. 
Their color will be determined based on their size.

## User Interaction

Users will setup of the configuration file and run the program. 
Once inside the program, they will be able to freely fly around their generated universe.



