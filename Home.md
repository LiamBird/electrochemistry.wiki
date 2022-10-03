# Electrochemistry code

This repository contains Python code for visualising and analysing electrochemistry data in Jupyter notebooks, designed for galvanostatic, cyclic voltammetry (CV) and electrochemical impedance spectroscopy (EIS) data collected using LAND, Arbin, and Biologic instruments. 
It also includes example and demonstrator Jupyter notebooks, for example to visualise the equivalent circuit model (ECM) fitting process for EIS data, or to demonstrate the implementation of other analysis code stored in this repository. 

The code was developed for lithium-sulfur (Li-S) batteries, and therefore the analysis processes (including analysing galvanostatic discharge voltage plateaus/ CV current peaks) are specific to Li-S chemistry.

The code was developed during my PhD project on developing operando characterisation techniques and graphene-based host matrices for lithium-sulfur batteries, and references to this code (in particular interactive notebooks) are included in my thesis. 

## Required packages
### General:
* **Numpy**
* **Pandas**: For loading Excel files output by electochemical software
* **Matplotlib**: (including pyplot, ticker, patches)

* **ipywidgets**: Required for interactive plots (eg displaying series of EIS spectra or series of capacity/ voltage curves one-by-one for clarity). See: [https://ipywidgets.readthedocs.io/en/stable/user_install.html](https://ipywidgets.readthedocs.io/en/stable/user_install.html)

### Electrochemistry-specific
* **impedance**: Required for EIS spectra fitting with ECMs. See: [https://impedancepy.readthedocs.io/en/latest/](https://impedancepy.readthedocs.io/en/latest/)

