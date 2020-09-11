In running MPI clean (september 2020):

PSF errors: these "can't" happen, because there is no PSF on disk to conflict with, and the underlying data (MSes) are identical.  Parameters are unchanged.  It is not clear what this error means.
```
    "2020-08-31 07:22:32\tSEVERE\ttclean::task_tclean::@c5a-s18:MPIClient+\tRuntimeError: Error in making PSF : Cannot open existing image : /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/G353.41_B6_spw4_12M_spw4.workdirectory/G353.41_B6_spw4_12M_spw4.n1.model : There is a shape mismatch between existing images ([1200, 1050, 1, 138]) and current parameters ([750, 640, 1, 138]). If you are attempting to restart a run with a new image shape, please change imagename and supply the old model or mask as inputs (via the startmodel or mask parameters) so that they can be regridded to the new shape before continuing.\n",
```

Looks like channel selection failed for this example:
```
"G337.92_B3_h41a_12M_cs_57819015.log":
 "2020-08-24 14:14:55\tSEVERE\tmpi4casapy::MPICommandServer::command_request_handler_service::@c6a-s25::MPIServer-7+\tRuntimeError: 2020-08-24 14:14:55\tSEVERE\tMPICommandServer::command_request_handler_service::SynthesisImagerVi2::defineImage::MPIServer-7 (file ../../synthesis/ImagerObjects/SynthesisImagerVi2.cc, line 545)\tError in adding Mapper : 2020-08-24 14:14:55\tSEVERE\tMPICommandServer::command_request_handler_service::SynthesisImagerVi2::appendToMapperList(ftm)::MPIServer-7\tAn image with 6 channel(s) cannot be divided into 16 chunks. Please set chanchunks=1 or choose chanchunks<nchan.\n",
```

Unsure how this can happen.  Looks like two instances of CASA reading from same file; should not happen.
```
'W51-IRS2_B3_n2hp_12M_57973972.log'
'2020-08-28 23:40:47\tSEVERE\tmpi4casapy::MPICommandServer::command_request_handler_service::@c2a-s18::MPIServer-2+\tRuntimeError: Error in running Minor Cycle : Error (Resource deadlock avoided) when acquiring lock on /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/W51-IRS2_B3_spw0_12M_n2hp.workdirectory/W51-IRS2_B3_spw0_12M_n2hp.n2.model/table.lock\n',
 '2020-08-28 23:40:47\tSEVERE\ttclean::MPICommandClient::command_response_handler_service::@c2a-s18:MPIClient\tCommand request with id 303 failed in server n# 2 with traceback Traceback (most recent call last):\n',
```

Don't know what this means:
```
'G337.92_B6_fullcube_12M_2_57819158.log'
   '2020-08-24 20:03:43\tSEVERE\ttclean::task_tclean::@c22a-s6:MPIClient+\tRuntimeError: Error in running Major Cycle : void minMax(T &min, T &max, const Array<T> &array) - Array has no elements\n',
   '2020-08-24 20:08:34\tSEVERE\ttclean::::@c22a-s6:MPIClient\tAn error occurred running task tclean.\n'])]
```


This one makes sense: somehow, files associated with `.image.tt0` exist, but `image.tt0` does not. Delete them, try again.
```
 ('W51-E_B3_12M_selfcal_58282216.log',
  ["2020-09-06 06:00:24\tSEVERE\ttclean::task_tclean::\tException from task_tclean : Invalid Image Parameter set : Model imaging_results/W51-E_B3_uid___A001_X1296_X10b_continuum_merged_12M_robust0_selfcal4.model.tt* exists, but a starting model of imaging_results/W51-E_B3_uid___A001_X1296_X10b_continuum_merged_12M_robust0_selfcal3.model.tt0,imaging_results/W51-E_B3_uid___A001_X1296_X10b_continuum_merged_12M_robust0_selfcal3.model.tt1, is also being requested. Please either reset startmodel='' to use what already exists, or delete imaging_results/W51-E_B3_uid___A001_X1296_X10b_continuum_merged_12M_robust0_selfcal4.model.tt* so that it uses the new model specified in startmodel\n",
   '2020-09-06 06:00:24\tSEVERE\ttclean::::\tAn error occurred running task 
```


This one is more of a problem as it comes from a conflict between an on-disk model and the startmodel we're telling it to use; that existing model should have been deleted OR startmodel should not have been specified.  Is there a programming error?
```
   "2020-09-04 20:12:51\tSEVERE\ttclean::MPIInterfaceCore::check_job::@c4a-s3:MPIClient+\tRuntimeError: Invalid Image Parameter set : Model /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/W51-E_B6_spw6_12M_spw6.workdirectory/W51-E_B6_spw6_12M_spw6.n1.model exists, but a starting model of imaging_results/W51-E_B6_spw6_12M_spw6.contcube.model is also being requested. Please either reset startmodel='' to use what already exists, or delete /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/W51-E_B6_spw6_12M_spw6.workdirectory/W51-E_B6_spw6_12M_spw6.n1.model so that it uses the new model specified in startmodel.\n",
```

This seems unlikely.  The filesystem has many TB free:
```
   '2020-08-29 03:27:23\tSEVERE\ttclean::task_tclean::@c40b-s1:MPIClient+\tRuntimeError: Error in Weighting : 2020-08-29 03:27:22\tSEVERE\tMPICommandServer::command_request_handler_service::AppInfo::workDirectory(uInt)::MPIServer-1 (file ../../casa/System/AppInfo.cc, line 109)\tNo work directory with at least 3MB free can be found.\n',
```

Why would an internal t/f mask copying operation fail?
```
'2020-08-27 23:20:03\tSEVERE\ttclean::MPICommandClient::command_response_handler_service::@c34a-s3:MPIClient+\tRuntimeError: Restoration Error  : Error in copying internal T/F mask : Invalid Table operation: SetupNewTable /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/W43-MM2_B6_spw1_12M_spw1.workdirectory/W43-MM2_B6_spw1_12M_spw1.n3.image/mask0 is already opened (is in the table cache)\n',
   '2020-08-27 23:20:07\tSEVERE\ttclean::::@c34a-s3:MPIClient\tAn error occurred running task tclean.\n'])]
```

???
```

   '2020-09-03 16:07:39\tSEVERE\ttclean::MPICommandClient::command_response_handler_service::@c3a-s23:MPIClient+\tRuntimeError: Error initializing the Minor Cycle for /orange/adamginsburg/ALMA_IMF/2017.1.01
355.L/imaging_results/G337.92_B3_spw2_12M_spw2.workdirectory/G337.92_B3_spw2_12M_spw2.n2 : Cannot open existing image : /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/G337.92_B3_spw2_12M_spw2.
workdirectory/G337.92_B3_spw2_12M_spw2.n2.mask : Error in opening Image : /orange/adamginsburg/ALMA_IMF/2017.1.01355.L/imaging_results/G337.92_B3_spw2_12M_spw2.workdirectory/G337.92_B3_spw2_12M_spw2.n2.mask
\n',
```



How frequent are each of these errors?  In the last 7 days (Aug 31-Sep 6):
```
{'RuntimeError: Error in making PSF': 805,
 'Error in making PSF : Cannot open existing image :': 792,
 'RuntimeError: Error in Weighting : Table DataManager error: ': 1,
 'cannot be created; it is in use in another process': 1,
 'SEVERE error encountered: model column was not populated!Therefore, populated model column': 5,
 'Please set chanchunks=1 or choose chanchunks': 93,
 'There is a shape mismatch between existing images': 772,
 'RuntimeError: Error in running Minor Cycle : Error (Resource deadlock avoided)': 10,
 'Exception from task_tclean : Error in running Major Cycle : Cannot open existing image :': 4,
 'Exception Reported: Error (Resource deadlock avoided) when acquiring lock on ': 15,
 'RuntimeError: Error in running Major Cycle : Directory: ': 1,
 'RuntimeError: Error initializing the Minor Cycle': 30,
 'RuntimeError: Error (Resource deadlock avoided) when acquiring lock on': 9,
 'oom-kill event': 138,
 'Array has no elements': 56,
 'Exception from task_tclean : Invalid Image Parameter set': 5,
 'Exception from task_tclean : Invalid Deconvolver Parameter set : Mask image ': 1,
 'RuntimeError: Invalid Image Parameter set : Model': 8,
 'No work directory with at least ': 4,
 'RuntimeError: Restoration Error  : Error in copying internal T/F mask': 26,
 'Exception from task_tclean : Restoration Error  : Error in copying internal T/F mask : Invalid Table operation: SetupNewTable': 7,
 'Exception Reported: Binning accounting': 45}
```

In the last 2 days, which is "fresh" MPI-only runs (Sep5-6):
```
{'RuntimeError: Error in making PSF': 25,
 'Error in making PSF : Cannot open existing image :': 16,
 'RuntimeError: Error in Weighting : Table DataManager error: ': 0,
 'cannot be created; it is in use in another process': 0,
 'SEVERE error encountered: model column was not populated!Therefore, populated model column': 0,
 'Please set chanchunks=1 or choose chanchunks': 3,
 'There is a shape mismatch between existing images': 13,
 'RuntimeError: Error in running Minor Cycle : Error (Resource deadlock avoided)': 2,
 'Exception from task_tclean : Error in running Major Cycle : Cannot open existing image :': 0,
 'Exception Reported: Error (Resource deadlock avoided) when acquiring lock on ': 0,
 'RuntimeError: Error in running Major Cycle : Directory: ': 1,
 'RuntimeError: Error initializing the Minor Cycle': 1,
 'RuntimeError: Error (Resource deadlock avoided) when acquiring lock on': 4,
 'oom-kill event': 15,
 'Array has no elements': 21,
 'Exception from task_tclean : Invalid Image Parameter set': 1,
 'Exception from task_tclean : Invalid Deconvolver Parameter set : Mask image ': 1,
 'RuntimeError: Invalid Image Parameter set : Model': 9,
 'No work directory with at least ': 0,
 'RuntimeError: Restoration Error  : Error in copying internal T/F mask': 19,
 'Exception from task_tclean : Restoration Error  : Error in copying internal T/F mask : Invalid Table operation: SetupNewTable': 0,
 'Exception Reported: Binning accounting': 7}
```

While running several manual tests investigating the beamsize issues. 
Exiting  CASA, deleting a junk .psf and starting again solved it  ...

```
2020-09-11 22:27:51	SEVERE	tclean::task_tclean::	Exception from task_tclean : Error in making PSF : FiledesIO::read - incorrect number of bytes (6912 out of 16380) read for file /lustre/roberto/ALMA_IMF/lines/beam_tests/G010.62_B3_spw1.split.contsub.concat.rewt/table.f21_TSM1
2020-09-11 22:27:53	SEVERE	tclean::::	An error occurred running task tclean.
```