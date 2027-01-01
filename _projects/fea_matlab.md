---
layout: page
title: FEA Solver in MATLAB
description: Wrote a program to solve a simple 2D FEA problems in MATLAB. Wrote APDL scripts to generate varying meshes and results.
img: assets/img/projects/fea_matlab/tri_stress_2.png
importance: 2
category: Other
---

As the final project in my FEA course at RIT, I created a MATLAB script to solve a torsional FEA problem using meshes generated in ANSYS APDL. The MATLAB script reads input data, generates stiffness matricies, inverts the matrix, and calculates the resulting stress in each element. In APDL, several scripts were written to automate the generation of meshes of varying density and dimensions. The results generated using the MATLAB script compared favorably to ANSYS generated results as well as existing literature. This page summarizes some of the more interesting parts of the project but a full report can be found <a href="/assets/pdf/FEA_Final_Proj.pdf" target="_blank" rel="noopener">here</a>.

<!-- <div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/fea_matlab/pend_anim.gif" title="pend_anim" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Animation of double pendulum model
</div> -->
