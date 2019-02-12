### Syntax
    gamma(dof)
    gamma()

### Description
_Eqn. 2.98_

Calculates the specific heat ratio of an ideal gas with total number of molecular degrees of freedom 'dof'. Default corresponds to Air. Typical values for 'dof' are 5 for diatomic gases and 3 for monatomic gases (Section A.8).

### Arguments
'dof::Integer': Molecular degrees of freedom of gas (Default: 5)

### See Also
C_p, spdofsnd, scaleht