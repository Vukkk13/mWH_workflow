This repository contains three Jupyter notebooks that take you from contrast-factor preparation to dislocation-density estimation with the modified Williamson–Hall (mWH) method (Ungár & Borbély).


## What's inside:

1) **Contrast_factor_calculations.ipynb**
Scrapes contrast-factor data from Anizc software (A. Borbély, J. Dragomir-Cernătescu, G. Ribárik, T. Ungár).
Output: tabulated contrast factors C_hkl for your reflections/temperatures.

2) **Contrast_factor_fitting.ipynb**
Fits the averate contrast factor versus temperature. Scraping a dense temperature grid is slow; fitting lets you scrape fewer points and interpolating reliably.
Output: Average contrast factor values for all required temperatures.

3) **modified_Williamson_Hall_method.ipynb**
Computes dislocation density using the mWH method (Ungár & Borbély).
Output: dislocation-density estimates.




## Inputs and assumptions:

1) **Diffraction data**: two columns per pattern:
	- 2theta (degrees) and intensity 
	- Provide one file per condition or a combined data with metadata.
2) **Known/required parameters**:
	- X-ray wavelength λ (e.g., 100 keV → λ≈0.124 A˚)
	- burgers vector b
	- Shape factor k (Scherrer)
	- Intrumental broadening 
	- Reflection list {hkl} and correspoding contrast factor values
	- Elastic constants/crystal symmetry as needed for C computation
3) **Preprocessing**:
	- Background subtraction and instrumental correction are required before line-broadening analysis.
	- Convert 2θ to  K=2sin⁡θ/λ where needed.




**References**:
- Anizc contrast factors: A. Borbély, J. Dragomir-Cernătescu, G. Ribárik, T. Ungár 
- mWH method: T. Ungár & A. Borbély, The Effect of Dislocation Contrast on X-ray Line Broadening: A New Approach to Line Profile Analysis 



Happy data analysis!

