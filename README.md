# HAQTDM vs SPnTDM Comparison

This project implements and compares two quantum network device allocation algorithms: HAQTDM (Hierarchical Adaptive Quantum Time Division Multiplexing) and SPnTDM (Shortest Path no Time Division Multiplexing) for quantum key distribution (QKD) networks.

## Overview

The code analyzes the performance of HAQTDM versus SPnTDM in terms of device count, cost, and resource utilization across different demand levels. HAQTDM uses time division multiplexing to share quantum devices across multiple links, while SPnTDM allocates dedicated devices for each link.

## Features

- Network topology creation with realistic link distances
- Traffic matrix generation based on shortest paths
- HAQTDM algorithm implementation with device sharing and penalty rates
- SPnTDM baseline algorithm
- Cost analysis including device costs, quantum channels, and switch ports
- Visualization of results with matplotlib
- Detailed device allocation breakdown

## Dependencies

- Python 3.7+
- numpy
- pandas
- matplotlib
- networkx

## Results

The analysis shows:
- HAQTDM typically requires fewer devices than SPnTDM
- Cost savings increase with demand level
- Resource utilization patterns differ between algorithms
- Detailed breakdowns for each demand level and time period
