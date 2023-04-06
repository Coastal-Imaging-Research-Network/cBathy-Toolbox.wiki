The main reason for bad results is bad input data, i.e. no waves are present.  The most direct way of testing the quality of the data is first to look at the time stacks to ensure that wave signals are present, and second to look at example phase maps to ensure that progressive waves are being detected.  A best first step in examining your data is to view the stack as a movie using the routines 
	[x,y,map,wt] = findInterpMap(xyz,pa,map,kn,doNan); 
Then
	out = useInterpMap2( in, map, weight );

This will result in the stack data being played as a movie so that you can ensure that you see visible waves progressing toward the beach (not, for example, a fog bank).

More detailed checks are made using the debug flag DOPLOTSTACKANDPHASEMAPS.  Since this aspect of debugging is done at run time, the easiest way to examine a data collection for Argus is to use analyzeSingleBathyRun(stackName) where you chose some representative stack.  Again, for non-Argus systems, this file may need editing to make it consistent with local conventions.  By default, the analysis will proceed from shoreward to seaward, so will commonly start with analysis locations on the beach or in the swash zone that are not very informative.  You can change to a more typical location (say just outside the surf zone) by specifying a new minx, maxx, dx, miny, maxy, dy to make a new analysis sub-array at locations that are much more representative.  For example, at Duck, I might use [200 250 25 700 750 25] to examine a set of analysis tiles that are slightly offshore and away from the FRF pier.

In debug mode, cBathy starts by producing two figures that allow you to examine the entire pixel data collection.  MATLAB Figure 10 shows example cross-shore and alongshore time stacks to test whether waves are visible in the original stack data.  The alongshore location for the cross-shore transect is determined by the params file field debug.TRANSECTY while the cross-shore location of the alongshore transect is determined by debug.TRANSECTX.  The user should set these values to be representative of where they wish to examine the waves.  The figure has a 2 by 2 array of plots with the upper two showing the location of the transect pixels from within the pixel array (just to confirm the locations) and the lower two subplots showing the time stacks for the cross-shore (left) and alongshore (right) transects.  The main diagnostic figure is the bottom left plot showing the cross-shore timestack.  Figure 2 shows an example stack from Duck, clearly showing the hoped-for oblique trajectories of waves as they progress landward (toward the left) in time (toward the bottom).  I have manually zoomed in on this figure to focus on a short time span so that the waves are more visible.  You should ensure that you also see shoreward wave progression.


 ![](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/blob/master/manual/timestack.png)

Figure 2. Representative cross-­‐shore time stack from cBathy plot figure 10,
subplot(2,2,3). Oblique trajectories from top right to lower left correspond to waves propagating from offshore to landward (left) as time passes (lower in the figure).
The figure has been manually zoomed (in the time axis) to allow propagation to be
clearly seen (you should also do this to ensure that you actually see wave propagation). The darker right hand portion of the figure is because those pixels are from a different camera than on the right and had a different gain. This is
normalized in the analysis so is not an issue.

cBathy Figure 11 shows phase maps over the entire collection array for each of the candidate frequencies, fB, selected by the user in the settings file. User manual Figure 3 shows several example frequencies (2 out of 11 possible fB values, in this case). The main point of this figure is also to determine if the pixel stack contains wave-­‐like motions. This is confirmed by seeing full color banding in this figure showing that cBathy is detecting wave phases changing spatially through the full range from –π to π (a smooth-­‐ish transition from blue through yellow to red then a jump back to blue) with spatial scales that seem comparable to ocean wave scales. Bad data will yield colors that are not the full range or will yield patterns without wave-­‐scale features. Note that these phase maps are created for a suite of individual (single) frequencies bands in the Fourier transform, so are typically quite noisy. Thus the patterns may look less organized than you might hope for ocean waves, particularly for frequencies with little ocean energy on that day. Similarly, some high frequencies may show up with long apparent wavelengths if they correspond to harmonics of a stronger low-­‐frequency wave swell. The main point is to ensure that wave-­‐like motions are detected.

Continuing after the prompt by hitting carriage return, cBathy will step through the analysis locations supplied by the user showing map results for each tile and frequency as well as numerical results. An example tile map is shown in Figure 4 below and has a 2 by 2 array of subplots (note that multiple plots will be made and may be lying on top of each other). The left two subplots show the observed and modeled phase surface for the first EOF for a particular frequency while the right plots show the observed and modeled amplitude maps. The observed phase map should show a phase ramp from right to left (jumping at each transition from π to – π), illustrating shoreward propagation of the wave. The magnitude and direction of wavenumber are found from the slopes of this phase surface.

 ![](https://github.com/Coastal-Imaging-Research-Network/cBathy-Toolbox/blob/version-2.0/manual/cBathy_fig3.png)

Figure 3. Phase maps for the entire collection domain for 2 of 11 possible frequencies from an example analysis. Colors show wave phase varying reasonably from –π to π with scales typical of ocean waves, confirming that the input stack data appears to have useful signals. Note that the higher frequency waves in the right panel have shorter wavelengths than the lower frequency waves on the left panel, consistent with the dispersion relationship.

 ![](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/blob/master/manual/phaseMapDomEOFTile.png)

Figure 4. Phase maps of the dominant EOF within an example analysis tile with EOF phase on the left and magnitude of the right. The observed values (upper panel) should match the modeled values (lower panel). This example is MATLAB window
4, so corresponded to the fourth-­‐most important analysis frequency for this tile.
 
The important aspect of tile phase maps like Figure 4 are that the observed and modeled phase maps looks alike. This means that the MATLAB fit to a progressive plane wave has been successful.  This debug option also lists the frequency dependent results for each tile, for example as shown below, a case for which the dominant 4 frequencies were saved (nKeep = 4 in the settings file).

    frequency 1 of 4, normalized lambda 44.4
    frequency 2 of 4, normalized lambda 39.3
    frequency 3	of 4, normalized lambda	35.0
    frequency 4 of 4, normalized lambda 31.3

    fDependent =

    fB: [0.0956 0.1156 0.0756 0.1756] 
    k: [0.1132 0.1362 0.0918 0.2145] 
    a: [0.0057 0.0435 0.0405 -0.0015]
    dof: [16.3925 18.9482 16.8483 17.5866]
    skill: [0.9522 0.9350 0.9020 0.8782] 
    lam1: [44.3637 39.2987 34.9696 31.2874] 
    kErr: [0.0549 0.0545 0.0549 0.0523] 
    aErr: [0.1827 0.1597 0.2297 0.0960]
    hTemp: [2.9704 3.0573 2.7807 3.0715]
    hTempErr: [2.9153 2.5250 3.3081 1.6877]

The first four lines list the normalized eigenvalue for each of the four dominant frequencies. These must exceed `lam1` from the setting file to be retained with large values like these indicating that the first EOF has a lot more energy than expected by chance. The following lines show all of the `fDependent` results from the `bathy` structure. It is often useful to look at the frequencies `fB` since these should be comparable to those from a wave gage; the wave angle, 'a', since these should make sense; the `skill` since this expresses the quality of the fit; and the individual
estimates of `depth`, `hTemp`, which should be reasonable and (ideally) consistent.


