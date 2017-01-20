cBathy is based on the linear dispersion relationship: 

σ<sup>2</sup>=_gk_ tanh(⁡_kh_)     (1)

where σ and k are the radial frequency (equals 2π the wave period, T) and radial wavenumber (equals 2π divided by the wave length, L), respectively, g is the acceleration due to gravity and h is the depth.  For the idealized lab conditions of a monochromatic wave field, the wave period and wavelength are easily identified so depth can be found as the only remaining unknown in equation (1).

In real seas, many complications arise. Waves are never monochromatic so the observed ocean surface is really the superposition of many sets of waves with different frequencies, wavelengths and directions (although each frequency-­‐ wavelength pair reasonably satisfies equation (1)). Moreover, optical contrast is dominated by short ocean wavelengths, or clutter, not the longer wavelengths that provide a better sensitivity to depth in equation (1) and contain the main energy that drives nearshore circulation. Also, optical data often includes serious contamination in the form of sun glint, rain drops on lenses and opaque fog. Manual intervention can eliminate these bad days, but this introduces an ongoing and unnecessary labor obligation.

As noted in HPH13, the goal of the cBathy algorithm is to extend previous work with an algorithm that is fully two-­‐dimensional but benefits from the high resolution capabilities of non-­‐Fourier spatial methods. The method must be robust to noise and unanticipated signals like:

- sun glare 
- passing clouds 
- rain spots on lenses 

The algorithm is designed to use confidence estimates that can be used in downstream products such as operational nearshore prediction models.

cBathy contains algorithms that reflect many decades of experimentation and experience. The goal of this user manual is to advise potential users on the implementation practices that will be most consistent with the assumptions and development philosophy of cBathy.
