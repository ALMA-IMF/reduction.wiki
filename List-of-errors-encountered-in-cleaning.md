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