# Reflection 1 - Initial Parametric Investigation and Aerodynamic Optimization
**Date**: December 31, 2026 \
**Project**: Aerodynamic Optimization of a Motorsport Rear Wing Using SolidWorks \
**Research Phase**: Preliminary Geometric Investigation and Design of Experiments

## 1. Research Objective
The objective of this project is to `investigate the aerodynamic characteristics of a custom-designed motorsport rear wing and identify a wing profile that provides an advantageous balance between downforce generation and aerodynamic drag at an operating velocity of 100km/h`. \
Initially, aerodynamic efficiency was selected as the primary optimization criterion:

$$
\eta = \frac{|C_L|}{C_D}
$$

where $C_L$ and $C_D$ represent the lift and drag coefficients, respectively.\
However, as the investigation progressed, I began questioning whether maximizing aerodynamic efficiency alone would necessarily produce the most adequate rear wing for motorsport applications. `While minimizing drag is important for straight-line performance, generating downforce is vital to improving tire performance and increasing cornering performance.`\
Therefore, the investigation evolved from `maximizing aerodynamic efficiency alone to examining the trade-off between downforce and drag.`

The objectives of this initial research phase were to: 
1. Develop a parametric rear-wing profile suitable for CFD analysis. 
2. Investigate the influence of individual geometric parameters on aerodynamic performance.
3. Explore the combined effects of multiple parameters using Design of Experiments and Optimization (DoE). 
4. Identify potentially optimal wing configuration and evaluate the reliability of the optimization methodology.

## 2. Geometric Design and Parameterization

### 2.1 Development of the Baseline Profile
My initial intention was to use an established NACA airfoil as the baseline geometry. However, accurately reproducing its profile in SolidWorks proved challenging. I therefore decided to `develop a custom airfoil using two spline curves representing the upper and lower surfaces`. Although this approach introduces limitations compared with established mathematical airfoil parameterizations, it `provides greater flexibility in modifying the geometry and offers an accessible starting point for investigating aerodynamic shape optimization`.\
To maintain a manageable experimental scope, I `reduced the geometry to four independent design variables`.

**Figure 1. Baseline custom airfoil profile and geometric constraints**
<img alt="standard shape" src="https://github.com/user-attachments/assets/2fd7d7b2-209c-47a8-8be4-1f4d978762db" />

### 2.2 Independent Design Variables
| Parameter | Description | Investigation Range |
|---|---|---|
| Entryup | Upper leading-edge spline control length | 0.05–0.20 m |
| Tailup | Upper trailing-edge spline control length | 0.15–0.30 m |
| Angle | Inclination of the chord line relative to the horizontal reference | 0–15° |
| RearAngle | Upper trailing-edge spline control angle relative to the horizontal | 10–25° |

The following geometric constraints were imposed:
- The lower leading-edge spline control length was `fixed at half of Entryup`.
- Both leading-edge spline `tangents were constrained vertically`.
- The lower trailing-edge spline control length was `fixed at half of Tailup`.
- The lower trailing-edge spline angle was constrained to be `15° greater than RearAngle`.
- The leading-edge-to-trailing-edge distance or the chord length was `fixed at 200 mm`.
- The wing span was `fixed at 1 m`.

These constraints reduced the number of independent parameters while preserving the ability to generate different airfoil profiles.

**Design Rationale**

The decision to simplify the geometry was primarily motivated by the `computational and methodological demands of my first independent research project`. Rather than attempting to optimize every geometric feature simultaneously, I prioritized developing a repeatable experimental procedure that could be expanded as my understanding improved. \
An important limitation is that changing spline control lengths and angles may simultaneously affect several aerodynamic characteristics, including maximum thickness, camber, and local curvature. \
Therefore, the four design variables should be `interpreted as geometric control parameters rather than independent physical characteristics of the airfoil`.

## 3. What If Analysis
### 3.1 Objective
The first stage of the investigation aimed to `determine how individual geometric parameters influenced the aerodynamic performance of the rear wing`. This was intended to provide an initial understanding of parameter sensitivity and role before attempting multi-variable optimization. 

### 3.2 Methodology
SolidWorks Flow Simulation was used to calculate the aerodynamic forces acting on the wing at a freestream velocity of 100km/h.\
The drag and lift coefficients were calculated using: 

$$
C_D = \frac{F_D}{\frac{1}{2}\rho V^2 A_{\mathrm{ref}}}
$$

$$
C_L = \frac{F_L}{\frac{1}{2}\rho V^2 A_{\mathrm{ref}}}
$$

The reference area was defined as:

$$
A_{\mathrm{ref}} = 0.2 \times 1.0 = 0.20 \ \mathrm{m^2}
$$

This fixed reference area was maintained across all simulations to provide a consistent basis for comparing aerodynamic performance.

Four parameter sweeps were conducted, each containing 16 design points. For each parameter sweep, the other parameters were kept constant as shown below. 

| Parameter | Values Investigated | Increment | Constant Value |
|---|---|---|---|
| Entryup | 0.05–0.20 m | 0.01 m | 0.1 m |
| Tailup | 0.15–0.30 m | 0.01 m | 0.2 m |
| Angle | 0–15° | 1° | 5° |
| RearAngle | 10–25° | 1° | 15° |

The aerodynamic efficiency of each design was subsequently calculated using:

$$
\eta = \frac{|C_L|}{C_D}
$$

### 3.3 Results and Observations

📁 **Full Simulation Results:** [View What If Analysis Folder](<../What If Analysis/>)

**Figures 2–5. Aerodynamic efficiency against each geometric parameter.**

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/7971f0fc-7448-4922-8f24-3dd3f5e56c2c" alt="Efficiency Graph 1" width="100%">
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/f03f1500-65a2-40c5-b012-f684422b9448" alt="Efficiency Graph 2" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/457a1c06-2b90-4295-b54e-2c873e59f4cd" alt="Efficiency Graph 3" width="100%">
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/b7d6c815-b11e-415e-9021-f8f695c89510" alt="Efficiency Graph 4" width="100%">
    </td>
  </tr>
</table>

The resulting scatterplots `did not reveal a clear monotonic relationship between any individual parameter and aerodynamic efficiency`. \
Across the investigated configurations, efficiency values were concentrated within a relatively narrow range of approximately 5.26–5.31. Despite substantial variations in the geometric parameters, the observed differences in aerodynamic efficiency were comparatively small. This was unexpected. I initially anticipated that changes in leading-edge and trailing-edge geometries would produce more distinguishable trends in aerodynamic performance. However, the results suggest that the relationship between geometry and aerodynamic efficiency may be more complex than initially assumed.

## 4. Multi-Variable Investigation - Design of Experiments and Optimization

### 4.1 Objective
Following the preliminary parameter sweeps, a Design of Experiments (DOE) study was conducted to `investigate the combined influence of the four geometric variables and identify promising wing configurations`. Unlike the individual parameter sweeps, this approach allowed multiple geometric parameters to vary simultaneously.

### 4.2 Methodology

A DOE study containing 30 design points was generated using the same four geometric parameters and their previously established ranges.

Each design point was evaluated using SolidWorks Flow Simulation.

The following aerodynamic quantities were recorded:

- Downforce
- Drag force
- Drag coefficient
- Downforce coefficient
- Aerodynamic efficiency

Initially, the optimization objective was to maximize aerodynamic efficiency. However, during the investigation, I reconsidered whether the highest efficiency ratio should necessarily define the optimal motorsport rear wing. A wing producing relatively little downforce may achieve a high efficiency ratio simply because its drag is exceptionally low. Although aerodynamically efficient, such a design may not provide sufficient downforce for the intended application.

I therefore explored an alternative optimization criterion:

**Maximize downforce while maintaining drag below an acceptable threshold.**

The optimization objective was thus defined as `maximizing the downforce
coefficient or the absolute value of lift coefficient while maintaining a drag coefficient below 0.0483`:

$$
\max {|C_{\mathrm{L}}|}
$$

Subject to:

$$
C_D < 0.0483
$$

This constraint was `introduced to prioritize downforce generation
while limiting the aerodynamic drag penalty`. The constraint value was determined based on the What If Analysis which showed that all Drag Coefficient values were less than 0.0483 with minimal difference amongst themselves. 

### 4.3 Results

📁 **Full Simulation Results:** [View DOE Folder](<../DOE/>)

The DOE identified the following candidate configuration as its preferred design.

| Parameter | Selected Value |
|---|---:|
| Angle | 9.62° |
| Entryup | 0.143 m |
| Tailup | 0.176 m |
| RearAngle | 10.51° |

The corresponding reported aerodynamic performance was:

| Metric | Result |
|---|---:|
| Downforce | 23.7195 N |
| Drag | 4.4754 N |
| Drag coefficient | 0.04817 |
| Downforce coefficient | 0.255 |
| Aerodynamic efficiency | 5.29996 |

These results suggest that the selected configuration provides a relatively favorable combination of downforce and drag within the sampled design space.

However, the configuration should currently be regarded as a **promising candidate rather than a verified global optimum**.

The reliability of this result depends on the coverage of the DOE, the accuracy of the response-surface model, and the numerical convergence of the underlying CFD simulations.


## 5. Unexpected Finding — A Previously Tested Design Performs Better

One of the most significant findings emerged when comparing the DOE-selected configuration with an earlier result from the What If analysis.

Design Point 4 from the Entryup parameter sweep, corresponding to Entryup = 0.08 m, produced the following reported results.

| Metric | DOE-Selected Candidate | What If — Design Point 4 |
|---|---:|---:|
| Downforce | 23.7195 N | 23.7842 N |
| Drag | 4.4754 N | 4.4791 N |
| Drag coefficient | 0.04817 | 0.04821 |
| Downforce coefficient | 0.255 | 0.25602 |
| Efficiency | 5.29996 | 5.31 |

The earlier design generated approximately 0.27% more downforce, with approximately 0.08% more drag, and a slightly higher aerodynamic efficiency.

Although the performance difference between the two configurations is relatively small, it is noteworthy that a design identified through the preliminary What If analysis appears to outperform the configuration selected through DOE optimization.

This finding was unexpected, as I had anticipated that the more comprehensive, multi-variable optimization approach would identify a superior aerodynamic configuration. The discrepancy raises questions about the reliability and limitations of the optimization methodology, which I intend to investigate further. 

## 6. Flow Visualization and Physical Interpretation

### 6.1 Observation

An additional unexpected observation emerged from the velocity cut plot of Design Point 4.

**Figure 6. Velocity magnitude cut plot of Entryup Design Point 4 (0.08 m).**
<img alt="Cut Plot 1  Design Point 4" src="https://github.com/user-attachments/assets/e10d6b8a-e0a7-48a9-8952-0907453350e3" />

The plot illustrates the velocity magnitude distribution around the airfoil, with a freestream velocity of approximately 27.78 m/s.

A particularly noticeable feature of Design Point 4 was the relatively large region of reduced airflow velocity immediately upstream of the leading edge, represented by the yellow contours in the velocity cut plot. Compared with the other configurations, this region appeared more pronounced.

My initial thought was that the reduction in velocity indicated greater obstruction of the incoming airflow, potentially contributing to increased aerodynamic resistance. However, this interpretation appears inconsistent with the relatively favorable aerodynamic performance of Design Point 4.

This raises an important question: **Why does a profile exhibiting a seemingly greater reduction in leading-edge airflow velocity achieve better aerodynamic performance than the DOE-selected configuration?**

Further investigation is required to determine whether my initial interpretation of the velocity distribution is correct.

## 7. Outstanding Research Questions
The results of this initial investigation have generated several questions that will guide the next phase of the project.

**Question 1 — Parameter Sensitivity**

Why do the individual geometric parameters show no clear relationship with aerodynamic efficiency? Are their effects genuinely small, or are they obscured by the efficiency ratio and interactions between variables?

**Question 2 — Aerodynamic Mechanisms**

How do Entryup, Tailup, Angle, and RearAngle individually affect pressure distribution, downforce, and drag?

**Question 3 — Parameter Interactions**

Do combinations of geometric parameters produce aerodynamic effects that cannot be explained by varying each parameter independently?

**Question 4 — Optimization Reliability**

Why did the DOE-selected configuration fail to outperform an earlier What If design? Is this caused by limited sampling, response-surface approximation, or numerical uncertainty? How can DOE model be improved to correctly investigate the optimal configuration?

**Question 5 — Flow Behavior**

Why does Design Point 4 exhibit a substantial region of reduced velocity near the leading edge while maintaining favorable aerodynamic performance?

**Question 6 — Experimental Refinement**

Would increasing the number of DOE design points improve the accuracy of the predicted optimum? How should additional design points be selected? Does meshing need improvement?

**Question 7 — RSM Errors**

What do the reported RSM errors represent, and how can they be used to assess the reliability of the response-surface predictions?

## 8. Next Steps

The next phase of the project will focus on improving the reliability and interpretability of the results rather than immediately increasing the number of simulations.

### Priority 1 — Verify Existing Results

Review the coefficient calculations, reference-area convention, optimization constraints, and convergence of the CFD force goals.

### Priority 2 — Investigate Individual Aerodynamic Forces

Plot downforce and drag separately against each geometric parameter to determine whether the apparently weak efficiency trends conceal stronger relationships.

### Priority 3 — Assess Numerical Uncertainty

Perform a mesh-independence study on the DOE-selected candidate and the higher-performing What If design.

### Priority 4 — Evaluate the Response-Surface Model

Examine RSM errors and compare predicted aerodynamic performance with independently simulated design points.

### Priority 5 — Refine the Optimization

If the existing model proves insufficiently accurate, introduce additional DOE design points in promising or poorly predicted regions of the design space.

### Priority 6 — Compare Flow Physics

Investigate pressure distributions, velocity fields, and flow separation behavior to explain the differences between the leading candidate designs.

## 9. Personal Reflection

This initial research phase has demonstrated that aerodynamic optimization is considerably more complex than simply adjusting geometric parameters and selecting the configuration with the highest calculated efficiency. It has also given me a greater appreciation for the enormous amount of time, resources, and engineering expertise that Formula 1 teams dedicate to aerodynamic development.

At the beginning of the project, I expected relatively straightforward relationships between airfoil geometry and aerodynamic performance, particularly because many of the fluid dynamics principles I had studied were presented through clearly defined mathematical relationships. However, my preliminary results challenged this expectation and revealed how much more there is to understand when applying theoretical principles to computational simulations. Even substantial geometric changes produced only small variations in aerodynamic efficiency, and a configuration identified through DOE did not outperform one of the designs from an earlier, simpler investigation.

Initially, these findings were confusing. However, they encouraged me to question not only the aerodynamic behavior of the wing but also the reliability of my experimental methodology. I am beginning to recognize that **identifying an optimal design requires more than obtaining a numerical maximum. It requires understanding why a particular design performs well, establishing confidence in the simulation results, and recognizing the limitations of the optimization method.**

Although the current investigation has not established a definitive optimal rear-wing profile, it has provided a foundation for further research and revealed several important areas for improvement. Moving forward, I intend to place greater emphasis on interpreting the underlying aerodynamic mechanisms, validating numerical results, and developing a more systematic optimization procedure. Ultimately, I believe that the process of questioning unexpected results, identifying methodological weaknesses, and refining my approach is one of the most valuable aspects of this project.

## 10. Hand-Written Notes

<table>
  <tr>
    <td width="50%">
      <img alt="KakaoTalk_20261231_174334963" src="https://github.com/user-attachments/assets/90932ab0-424a-41f8-836b-282fcb233df7" />
    </td>
    <td width = "50%">
      <img alt="KakaoTalk_20261231_174334963_02" src="https://github.com/user-attachments/assets/4475b527-59ed-4fe6-b09e-4d2739ca705e" />
    </td>
  </tr>
</table>

