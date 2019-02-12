### Syntax
    C_p(dof, Mw)
    C_p()

### Description
_Eqn. 2.98_

Calculates the specific heat capacity Cp of an ideal gas with total number of molecular degrees of freedom 'dof' and molecular weight 'Mw'. Default corresponds to Air. Typical values for dof are 5 for diatomic gases and 3 for monatomic gases (Section A.8).

### Arguments
'dof::Integer': Molecular degrees of freedom of gas (Default: 5)

'Mw::Real': Molecular weight, amu or kg/mol (Default: 28.97)

### See Also
gamma, C_v, spdofsnd, scaleht