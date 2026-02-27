Raman spectroscopy offers a powerful, label-free way to characterize the chemical composition of biological and chemical samples. It is a relatively low-cost and non-destructive method, making it highly attractive for applications in bioprocess monitoring, chemical screening, and quality control. In recent years, significant efforts have been made to establish Raman spectroscopy as a Process Analytical Technology (PAT) tool in bioprocess engineering, where in situ and real-time measurements are critical for process understanding and control. However, models trained on Raman spectra from one device often fail to generalize across instruments from different vendors due to subtle differences in hardware and signal processing. This challenge asks for machine learning approaches that utilize information derived from Raman spectra in different measurement setups to predict concentrations of three analytes - glucose, acetate, and magnesium sulfate - which are commonly found in bioprocess samples. You'll tackle a real-world transfer learning problem in spectroscopy. Your goal is to build a machine learning model that generalizes across multiple Raman devices and can adapt to a new measurement setup with minimal additional data.

</br>
Raman spectra from 8 devices (with known concentrations) https://doi.org/10.1016/j.saa.2025.125861 paper from Lange et al.
Spectra measured with the new multiplexed system for one full 96-well plate (with known concentrations). There were two spectra recorded for every well of the plate.
The spectra from a second 96-well plate with unknown concentration.
All spectra available for the challenge are raw spectra without further processing. The spectra of the transfer plate and the 96 spectra were recorded with a Metrohm i-Raman Plus 785 Spectrometer, that features an excitation wavelength of 785nm. The recorded spectra consist of 2048 data points spanning the wavenumber range from 65 cm⁻¹ to 3350 cm⁻¹, with laser power adjustable up to 455 mW to enable fast data acquisition. See further technical details under https://arxiv.org/abs/2504.11234



transfer_plate.csv - the training set
96_samples.csv - the test set



