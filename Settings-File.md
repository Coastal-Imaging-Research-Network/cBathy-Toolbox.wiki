The settings file contains all the site-­‐specific analysis parameter in one structure, ‘params’. 

For Argus, settings files are m-­‐files that are stored in the directory cBathy/SETTINGS/ and are named after the Argus station name. For example, for the site argus02a (our name for Duck), the m-­‐file is called argus02a and has the following content:

    ######################################################
    %%% Site-specific Inputs 
    params.stationStr = 'argus02a';
    params.dxm = 10;  % analysis domain spacing in x 
    params.dym = 25;                     % analysis domain spacing in y 
    params.xyMinMax = [80 500 0 1000];   % min, max of x, then y
    % default to [] for cBathy to choose 
    params.tideFunction = 'cBathyTide'; 	% tide level function for evel

    %%%%%%% 	Power user settings from here down 	%%%%%%%
    params.MINDEPTH = 0.25; 	% for initialization and final QC
    params.QTOL = 0.5; 		% reject skill below this in csm 
    params.minLam = 10; 	% min normalized eigenvalue to   proceed 
    params.Lx = 2*params.dxm; 		% tomographic domain smoothing 
    params.Ly = 2*params.dym; 		%
    params.kappa0 = 2;                   % increase in smoothing at outer xm 
    params.DECIMATE = 1;             % decimate pixels to reduce work load. 
    params.maxNPix = 80;        % max num pixels per tile (decimate excess)

    % f-domain etc.
    params.fB = [1/18: 1/50: 1/4]; 	% frequencies for analysis (~40 dof)
    params.nKeep = 4; 	% number of frequencies to keep

    % debugging options 
    params.debug.production = 1;
    params.debug.DOPLOTSTACKANDPHASEMAPS  = 1; 	% top level debug of phase 
    params.debug.DOSHOWPROGRESS = 1; 			      
    % show progress of tiles 
    params.debug.DOPLOTPHASETILE = 1; 	% observed and EOF results per pt 
    params.debug.TRANSECTX =  200; 		
    % for plotStacksAndPhaseMaps 
    params.debug.TRANSECTY = 900; 		% for plotStacksAndPhaseMaps

    % default offshore wave angle. 	For search seeds. 
    params.offshoreRadCCWFromx = 0;

    params.nlinfit = 1;                 % flag, 0 = use LMFnlsq.m to do non-linear fitting
    ######################################################


The main items to change for a new site are the first five entries. 
 - **stationStr** is simply the Argus name of this site, which is used to key the proper tide retrieval and also to select the correct form for the process error in findProcessError (and possibly some minor labeling issues). 
 - **dxm** and **dym** are the desired cross-­‐shore and alongshore spacing for analysis points (discussed in [the Sampling Array](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/The-Sampling-Array)).
 - **xyMinMax** specifies the spatial extent of the analysis grid. If no values are entered for xyMinMax, the program will default to values that just span the supplied pixel array. However, this can create problems if the pixel array changes size at any point in the collection lifetime because the returned bathymetry arrays will change size and the Kalman filter will crash. So it is better to hard code analysis domain limits in xyMinMax. 
 - **tideFunction** is a user provided function that will be called to find the tide elevation correction. This may require some user fiddling for non-­‐standard Argus sites.

The next section of code is described as being for power users only (down to the f-­‐ domain section) and can be changed, but only if you understand what you are doing. 
 - **MINDEPTH** is the limit set for the nonlinear depth search in phase 2 (i.e. values outside these limits are rejected and nan’s returned). MINDEPTH is invoked because shallow water celerity is not valid in the swash, so this should not likely be changed. 
 - **QTOL** and **lam1** are threshold quality control parameters. Results will be rejected if the skill of the fit in phase 1 is less than QTOL or if the normalized variance explained by the first EOF is less than lam1 (see HPH13). These values can be reduced if data sets will always be noisy for some reason and answers are still desired. But this is not recommended.
 - **Lx** and **Ly** are smoothing length scales for a) selecting the subset of pixels that should influence the analysis at any analysis point, and b) the spatial extent of the Hanning smoothing function in several weighting schemes in the analysis. It should be determined as the reasonably desired spatial resolution of the underlying bathymetry. Allowing these values to scale as twice the pixel spacing (as illustrated) forces consistency in the analysis and also ensures that a reasonable number of pixels are included in fitting phases to a planar surface. Since the natural scales of morphology typically become larger offshore, it makes sense to increase this smoothing scale from the shoreward to the seaward boundary. 
 - **Kappa0** is a multiplier that increases Lx and Ly linearly from the shoreward to the seaward boundary (so smoothing increases linearly from Lx and Ly at the shoreward boundary to kappa0 times these values at the seaward boundary). For a site like a tidal delta for which shorter scale features may be widespread, kappa0 should be set to 1.0 (no increase). Note that the effects of currents in this type of environment are not accounted for yet in cBathy so errors will occur (this is an ongoing research problem). The increase in Lx due to kappa0 > 1 means that the number of pixels in each analysis tile will also increase. Since execution time depends on the square of the number of pixels, this can slow processing substantially. 
 - **maxNPix** sets a maximum number of pixels per tile, with the residual removed by decimation. Note that the example value of 80 points yields plenty of data for fitting the phase data to a planar surface (80 points to solve to two slope values).  
 - **DECIMATE** allows brute force decimation of excess pixels and was used in development to speed processing. This should not be changed unless you need speed for debugging.
 - **minValsForBathyEst** is the minimum number of pixels allowable for a successful solution.
 - **shortLengthNFreqs** specifies the minimum number of frequencies per frequency band for which you can still use the coherence sorting methods for prioritizing frequencies.  If you have less than this number (because you have short record lengths) then you should use the special development version, 3.0, of cBathy.
 - **fB** is the list of frequencies for phase 1 analysis.  The range of frequencies (min and max) should match the likely wave frequencies that will be encountered at your site.  For example, Pacific Ocean beaches may see periods as long as 18 s and down to 3 or 4 seconds whereas a semi-enclosed sea may see no waves longer than 10 or 12 seconds.  Note that short waves are sensitive only to shallow depths, so are not as helpful as longer period waves.  The frequency resolution (in this case, 1/50) should be selected to yield a cross-spectrum with adequate stability.  Functionally, this means that each frequency band (1/50 Hz wide in this case) should include approximately 20 Fourier frequencies (40 degrees of freedom), so the frequency resolution should be chosen as around 20 divided by the length of the time series in seconds (1024 s for typical Argus collections).  Higher resolutions can be used (fewer Fourier frequencies than 20) but choices should be made with a good understanding of the signal processing consequences.  
 - **nKeep** is the number of frequencies that will be analyzed, prioritized by the overall coherence over the analysis tile for each frequency.  Increasing this number will slow computation and could provide better stability in cases with broad spectral energy (waves with a wide range of frequencies typically present), but in most cases examining extra frequencies will simply be analyzing noise with little gain.
 - **RadCCWFromx** is the offshore wave angle, measured in radians CCW from shore normal, that serves as the seed for the nonlinear search in phase 1. Typically this value will be 0.0 on the assumption that waves will, on average, come from offshore. For a site for which waves predominantly come from a particular direction, changing his value may improve the speed of the search. Note that this value is in RADIANS. Changing this value is not recommended except for very special cases.{This value does not appear to be used in V2.0}.
 - **nlinfit** allows you to run the analysis without the matlab toolbox that includes nlinfit, substituting instead an open source version LMFnlsq.m which is a bit slower.  Note also that despite the phase I calculations using automated tile sizing, you still need to specify Lx, Ly and kappa0 fields since these are used in the phase II smoothing.
The debugging options in params will be discussed in the section on debugging.
