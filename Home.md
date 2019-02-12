# Overview

AA210A_Functions.jl is a Julia module created to make many common compressible flow calculations less tedious and more reliable to type in. Below is a list of included functions. The 'meta' functions `NormShock`, `FindMach`, `OblShock`, and `aratio` consolidate other functions under one, or a few methods.


|**Function Name**| **Function Description**                   |**Eqn. No.**|
|:----------------|:-------------------------------------------|:-----------|
|           gamma | Specific Heat Ratio                        | (2.98)     |
|             C_p | Heat Capacity at Constant Pressure, J/kg-K | (2.98)     |
|             C_v | Heat Capacity at Constant Volume, J/kg-K   | (2.98)     |
|        spdofsnd | Speed of Sound, m/s                        | (2.112)    |
|             PtP | Stagnation/Static Pressure Ratio           | (5.85)     |
|             TtT | Stagnation/Static Temperature Ratio        | (5.77)     |
|   **NormShock** | **Normal Shock Jump Relations**            | **⤓⤓⤓**  |
|     *Mach2Norm* | *Normal Shock Exit Mach*                   | *(9.60)*   |
|      *T2T1Norm* | *Normal Shock Static Temperature Ratio*    | *(9.73)*   |
|      *P2P1Norm* | *Normal Shock Static Pressure Ratio*       | *(9.56)*   |
|    *Pt2Pt1Norm* | *Normal Shock Stagnation Pressure Ratio*   | *(9.66)*   |
|      *r2r1Norm* | *Normal Shock Density Ratio*               | *(9.97)*   |
|        FindMach | Find Mach Number from Parameter Ratios     |            |
|    **OblShock** | **Oblique Shock Jump Relations**           | **⤓⤓⤓**  |
|       *deflang* | *Oblique Shock Flow Turn Angle θ (deg)*    | *(12.15)*  |
|    *deflangsol* | *Oblique Shock Angle Solver*               | *(12.15)*  |
|      *Mach2Obl* | *Oblique Shock Exit Mach*                  | *(12.7)*   |
|       *T2T1Obl* | *Oblique Shock Static Temperature Ratio*   | *(12.7)*   |
|       *P2P1Obl* | *Oblique Shock Static Pressure Ratio*      | *(12.7)*   |
|     *Pt2Pt1Obl* | *Oblique Shock Stagnation Pressure Ratio*  | *(12.8)*   |
|       *r2r1Obl* | *Oblique Shock Density Ratio*              | *(12.7)*   |
|      **aratio** | **A\*/A = f(M)**                           |**(10.16)** |
|     *aratiosol* | *A\*/A = f(M) Solver*                      | *(10.16)*  |
|           Fanno | Fanno Line Relations                       | (11.31)    |
|        Rayleigh | Rayleigh Line Relations                    | (11.47)    |
|           PMang | Prandtl-Meyer Expansion Angle ω (deg)      | (12.38)    |
|        PMangsol | Prandtl-Meyer Expansion Angle Solver       | (12.38)    |
|   ShockTubeP4P1 | Shock Tube Initial Pressure Ratio          | (13.64)    |
|     ShockTubeUp | Shock Tube Piston Velocity Up              | (13.59)    |
|      ChokedCond | Pressure Ratio for Choked Flow Pt/Pa       | (10.26)    |
|      NozzleMach | Fully Expanded Nozzle Exit Mach Number     | (10.25)    |
|         scaleht | Atmospheric Scale Height, m                | (2.119)    |
|         shockRe | Shock Reynolds Number (ρUδ)/μ              | (9.96)     |
|       CJDetMach | Chapman-Jouget Detonation Mach Number      | (11.61)    |