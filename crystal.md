# Atom

```python
from pynabi.crystal import Atom
```

## constructor

```python
def __init__(self, Z: int, pseudos: str) -> None
```
Constructs an atom from its atomic number `Z` and name of the pseudopotential file name


## of

```python
def of(symbol: str) -> Atom
```

Static method that constructs an atom from its element symbol. The atom number is inferred and the pseudo potential file name becomes `"<symbol>.psp8"`.

```python
Si = Atom.of("Si") # -> Z = 14, pseudo at "Si.psp8"
Xe = Atom.of("Xe") # -> Z = 54, pseudo at "Xe.psp8"
```

> Avoid calling this method multiple times with the same atom symbol. Define a constant and use that instead where needed: in this way pynabi will declare only one atom in the abinit file


# AtomBasis

```python
from pynabi.crystal import AtomBasis
```

## constructor

```python
def __init__(self, *atoms: tuple[Atom,Vec3D], cartesian: bool = False) -> None
```

Construct an atom basis provided with tuples of atom + position. If cartesian is `False` the position is in reduced coordinates (taken with respect to the primitive vectors of the lattice), otherwise they are defined in the cartesian space.

```python
from pynabi import Vec3D as V

Si = Atom.of("Si")
basis = AtomBasis(
    (Si, V.zero()),
    (Si, V(0.5, 0.0, 0.25))
)
```

> Please define the atoms before all the atom basis definitions. In this way pynabi can detect the use of the same atom in multiple places and declare it only once in the abinit input file.

## ofOne

```python
def ofOne(atom: Atom) -> AtomBasis
```

Static method to create an atom basis with only one atom in the origin.


# Lattice

```python
from pynabi.crystal import Lattice
```

## fromAngles

```python
def fromAngles(angles: Vec3D, scaling: Vec3D | Pos3D) -> Lattice
```

Constructs a lattice from its angles (&alpha;, &beta;, &gamma;). Each component of the scaling is applied respectively to each primitive vector (e.g. `a = scaling[0]`).

## fromPrimitives

```python
def fromPrimitives(a: Vec3D, b: Vec3D, c: Vec3D, scaling: Vec3D | Pos3D) -> Lattice
```

Constructs a lattice from its primitive vectors (a,b,c). Each component of the scaling is applied respectively to each component of the primitive vector (e.g. `(scaling[0]*a[0], scaling[1]*a[1], scaling[2]*a[2])`).

## Common lattices

For some common lattices (listed below), static methods are available to define them more easily.

 - CUB, BCC, FCC: from lattice constant `a: float|Length`
 - HEX, TET, BCT: from lattice constants `a: float`, `c: float` and optional length unit
 - ORC, ORCC: from lattice constants (a,b,c) as `Vec3D | Pos3D`


# Common crystals

For many common crystals, helper functions that define lattice and atom basis are available. Depending on the crystal, they take one or two atoms as arguments + the dimensions. The crystals are the following (except for HCP, the function name is `<crystal>Like`):
 
 - CsCl
 - RockSalt
 - Fluorite
 - ZincBlende
 - Wurtzite
 - NiAs
 - HCP