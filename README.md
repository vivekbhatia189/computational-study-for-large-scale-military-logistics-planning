# Static Time Discretization and LP-and-Fix Configurations for Large-Scale Military Logistics Planning: A Computational Study

**Author:** Vivek Bhatia  
**Institution:** University of Wisconsin–Madison  
**Research Advisor:** Professor Jeffrey Linderoth  
**Project Support:** Office of Naval Research

## Research Report

[Read the research report](report/)

## Overview

This study examines how static time discretization and LP-and-fix configurations affect logistics outcomes and computational performance in the LOGMIP military logistics model. Computational experiments compare alternative configurations across seven instances: alaska, bstx, lstx_i1, lstx_i2, bahamas, pacific, and ukraine.

The analysis considers Final Shortage, Average Safety Deficit Quantity, and solver performance to determine preferred configurations for each instance among those tested.

## Scope of the Study

- Statistical assessment of random-seed sensitivity in Final Shortage and Average Safety Deficit Quantity
- Baseline comparisons across static discretization intervals with LP-and-fix disabled
- Analysis of cumulative trip-duration distributions and average durations by transportation mode
- Extended baseline runs for unresolved configurations
- Targeted experiments with cautious and aggressive LP-and-fix configurations
- Comparisons of objective convergence, solution quality, and computational effort

## Main Findings

Preferred discretization intervals vary across instances, and finer intervals do not consistently produce better outcomes within the available computational budget. LP-and-fix can help obtain useful solutions, but its effectiveness depends on the instance and fixing configuration.

Trip-duration distributions provide guidance for choosing candidate discretization intervals to test, rather than a universal rule for determining the best interval. The report discusses these findings alongside the statistical and computational limitations of the experiments.

## Repository Contents

- **Research report:** Methodology, model description, computational experiments, results, and conclusions
- **Model documentation:** Reference documentation for the underlying LOGMIP formulation
- **Supporting data:** Data files accompanying the computational analysis

## Research Background

This research began in September 2025 and continued across successive versions of the LOGMIP codebase and logistics instances. The work expanded following my appointment as a Research Assistant in June 2026.

The report focuses on the latest LOGMIP implementation used in the study and updated instances drawn from military exercises and compiled in August 2026.

## Acknowledgments

This work forms part of a project supported by the Office of Naval Research. I am grateful to Professor Jeffrey Linderoth for his guidance, time, and continued support throughout the research.
