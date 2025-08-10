# 🧬 Automated Cell Migration Quantification via Scratch Assay Segmentation

This repository provides an automated solution for quantifying cell migration using scratch assays. By leveraging image processing techniques, the tool segments wound areas from time-lapse microscopy images to measure cell migration rates over time.

<div align="center">
  <p>
    <img src="results/input_animation.gif" width="250"/>
    <img src="results/entropy_animation.gif" width="250"/> 
    <img src="results/binary_animation.gif" width="250"/> 
  </p>
</div>
<div align="center">
  <p>
    <img src="scratch_results.png" width="600"/>
  </p>
</div>

---

## 📌 Overview

Cell migration is a fundamental process in various biological phenomena, including wound healing, cancer metastasis, and tissue development. Traditional methods for assessing cell migration often involve manual measurements, which can be time-consuming and subject to observer bias. This project aims to automate the quantification of cell migration by segmenting wound areas in microscopy images and calculating the rate of closure.

---

## 🛠️ Features

- **Automated Segmentation:** Utilizes advanced image processing algorithms to identify and segment wound areas in time-lapse microscopy images.
- **Quantitative Analysis:** Computes the rate of wound closure over time, providing objective metrics for cell migration.
- **Visualization:** Generates visual representations of segmented wounds and migration progress for easy interpretation.
- **Batch Processing:** Capable of processing multiple images or time-lapse sequences efficiently.

---

## Installation

Use the package manager [pip](https://pip.pypa.io/en/stable/) to install the dependencies.

```bash
pip -r requirements.txt
```
