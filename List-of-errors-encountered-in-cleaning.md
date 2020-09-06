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
