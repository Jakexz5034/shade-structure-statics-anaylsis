# Shade Structure Statics Analysis

![Statics](https://img.shields.io/badge/Engineering-Statics-24527a)
![Methods](https://img.shields.io/badge/Methods-FBD%20%7C%20SFD%20%7C%20BMD-4f772d)
![Course](https://img.shields.io/badge/Course-ENGR%2030-b5651d)

A team-based structural statics study of the Grand Oak Terrace shade structure at Irvine Valley College. The project evaluates rain loading on the fabric shade sails, support reactions and internal forces in the front arch, and member forces in the front frame.

The complete 18-page analysis is available in [docs/shade-structure-statics-analysis.pdf](docs/shade-structure-statics-analysis.pdf).

## Project Overview

The existing campus structure was documented, approximated with tractable statics models, and analyzed using methods from an introductory engineering statics course. The team also produced a CAD model and a 1:96 scale physical model.

```mermaid
flowchart LR
    O["Observe and measure<br/>existing structure"] --> A["Define assumptions<br/>and approximations"]
    A --> S1["Shade sail<br/>rain-load analysis"]
    A --> S2["Front arch<br/>FBD, SFD, and BMD"]
    A --> S3["Front frame<br/>method of sections"]
    S1 --> R["Engineering report<br/>and scale model"]
    S2 --> R
    S3 --> R
```

## My Role

Jake Trac contributed analysis and project documentation as part of Team Truss Me.

Team members:

- Reese Iliev: team lead and modeler
- Jake Trac: analysis and documentation
- Darius Vinopal: analyst
- Tao Yan: analyst
- Adish Syed: analyst

## Structure and Assumptions

| Property | Approximation |
| --- | --- |
| Width | `18 m` |
| Height | `11 m` |
| Length | `10 m` |
| Pillar diameter | `45 cm` |
| Connector-rod diameter | `22 cm` |
| Frame-truss diameter | `12 cm` |
| Structural members | Carbon steel |
| Shade sails | HDPE fabric |

The analysis assumes a symmetric structure and weightless members. The curved front arch is approximated as a horizontal beam for the beam analysis and as a straight frame for the frame analysis.

## Analysis Scope

### 1. Shade Sail Rain Loading

The three shade sails were evaluated for heavy-rain loading using centroid concepts, external-force analysis, a reported HDPE bursting strength of `422 lbf`, and a `7:1` safety factor.

For Sail 1, the report estimates a supported water capacity of approximately `82 L`, accounting for its three support points.

### 2. Front Arch

The front arch supporting stage lights was simplified as a horizontal beam. The study includes:

- Free-body diagram
- Support-reaction calculations
- Shear-force diagram
- Bending-moment diagram

### 3. Front Frame

The front structural frame was analyzed with concentrated loads representing five `80 kg` stage lights. Free-body diagrams and the method of sections were used to evaluate internal member forces.

### 4. Physical Model

- CAD modeled in Onshape
- Printed on a Creality K1
- PLA filament
- `1:96` scale

## Engineering Methods Demonstrated

- Structural idealization and documented assumptions
- Centroid calculations
- External-force equilibrium
- Free-body diagrams
- Support reactions
- Shear-force and bending-moment diagrams
- Method of sections
- Safety-factor application
- CAD modeling and rapid prototyping

## Repository Structure

```text
.
|-- docs/
|   |-- METHODOLOGY.md
|   `-- shade-structure-statics-analysis.pdf
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Limitations

- Dimensions were approximated from the existing structure rather than construction drawings.
- Curved structural members were simplified into straight-member models.
- Member self-weight was neglected.
- Material selections and loads are assumptions for coursework, not a certified structural assessment.

## Disclaimer

This repository documents an academic statics exercise. It is not a professional structural evaluation and must not be used for construction or public-safety decisions.

## License

Repository documentation is available under the [MIT License](LICENSE). The included course report remains attributed to Team Truss Me.
