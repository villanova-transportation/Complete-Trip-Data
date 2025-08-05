# Complete Trip Dataset

## Overview
The **Complete Trip Dataset** is a privacy-preserving, nationwide mobility dataset capturing individual trips from origin to destination across various transportation modes (car, bus, rail, walk/bike). Derived from location-based services (LBS) data collected from mobile devices, this dataset provides high-resolution, multimodal travel sequences while ensuring user privacy through advanced anonymization and imputation techniques. The initial release focuses on data from six counties in Utah (Salt Lake, Utah, Wasatch, Summit, Davis, and Weber) during 2020, covering over 28 million trips from more than 280,000 unique devices.

This repository contains documents, Complete Trip sample data and supplementary datasets related to the Complete Trip Dataset, as described in the paper *"Complete Trip: An Open and Privacy-Safe Dataset of Multimodal Travel Sequences for Urban Transportation Systems Analysis"* by Weiyu Luo, Ruohan Li, Xin Wu, and Chenfeng Xiong.

## Dataset Features
- **Multimodal Coverage**: Includes car, bus, rail, and walk/bike trips, enabling comprehensive mobility analysis.
- **Privacy-Preserving**: Masks device/date mapping and spatial/temporal aggregation to protect user identities while retaining analytical utility.
- **High-Resolution**: Captures detailed trip attributes, including origins, destinations, modes, and paths mapped to General Modeling Network Specification (GMNS) networks.
- **Applications**: Supports activity-based modeling, transit demand analysis, network performance evaluation, and disaster response planning.

## Repository Contents
- **/docs**: Documentation, including the dataset schema, field definitions, and methodology details.
- **/data**: Sample Complete-Trip dataset for the six Utah counties in 2020.
- **/supplemental**: Supplementary datasets. 