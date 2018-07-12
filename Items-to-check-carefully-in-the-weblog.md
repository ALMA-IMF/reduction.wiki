# So far this is a random collection of items to specifically check on the weblogs to verify the data quality

## On the Home page:
* Sky setup: elevation range (and in general check that calibrators are not too far)
* Field/Intent vs. time to make sure all necessary calibrations are performed
* Note if there are very few TSYS measurements (e.g., if only a single TSYS measurement is performed at the beginning of observations)

## On the ByTask page:
* Amount of flagging (note whether it is very high; maybe >50%?)
* Tsys measurements: look for outliers and contaminating lines
* Bandpassflag: drops in the bandpass amplitude?
* Applycal: here one can also check the amplitude loss of the bandpass, in addition any unflagged bad data that remains should be seen here. Higher noise in certain spws. 
* Findcont: average spectrum of the image per spw: look for strange things, e.g., atmospheric emission lines.

## Additional checks that would be good to have:
*  Extract calibrators and their measured fluxes
*  Compare flux levels on consecutive MS and spws
*  Extract and compare measured flux of amplitude calibrator versus the ALMA database
*  Check astrometry