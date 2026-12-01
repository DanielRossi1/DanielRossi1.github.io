---
layout: page
title: ToF-Thermal-Cam-Array
description: A Synchronized RGB, Time-of-Flight and Thermal Sensor Hub (work in progress)
img: assets/img/projects/ToFThermalCamArray/sensor-bundle.jpeg
importance: 8
category: tools
related_publications: false
---

<div class="row">
    <div class="col-sm-8 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid path="assets/img/projects/ToFThermalCamArray/sensor-bundle.jpeg" title="Sensor bundle" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The sensor bundle: RGB camera, multizone Time-of-Flight sensor and thermal camera.
</div>

> _Ongoing research project: this page will be extended as the work progresses._

## Overview

Monocular depth estimation is an ill-posed problem, and it struggles exactly where robots need it most: extreme lighting, motion blur and textureless surfaces. This project builds a low-cost, synchronized multimodal acquisition hub that pairs an **RGB camera** with an **8×8 multizone Time-of-Flight** sensor, used as a sparse **metric anchor** for depth, and a **thermal camera**.

The goal is to collect aligned data for robust depth estimation and object detection on embedded hardware.

## Resources

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
    <div class="repo p-2 text-center">
        <a href="https://github.com/DanielRossi1/ToF-Thermal-Cam-Array" class="btn btn-primary z-depth-1">
            <i class="fab fa-github"></i> View Code
        </a>
    </div>
</div>
