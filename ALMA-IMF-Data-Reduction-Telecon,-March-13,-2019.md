# Agenda

1. Imaging update
  * add your images to the google document
  * go over fields that have been imaged, especially those that weren't covered last week
  * reassess: is automultithresh working?  We have some evidence that it is not (see slack)
     * see also notebooks here: https://github.com/ALMA-IMF/notebooks/tree/master
  * Go over clean parameters, masking, and reproducibility.
     * Proposal: Each field will have its own clean parameters to be tuned.  Custom masks can be used, but must be made in a reproducible way.
     * https://github.com/ALMA-IMF/reduction/pull/10

2. Continuum subtraction (Jordan)
  * look at example continuum images



## Notes on reproducibility
# EDIT/ALERT: this doesn't actually work because `tclean.parameters` doesn't store everything. 
In order to ensure that we can track exactly what `clean` parameters are used for any given image, we will use CASA's history appending capability to write those parameters to the headers of images. For example, this snippet shows how to add history information to a given image using CASA's image analysis (`ia`) tool:

```
# the imports are only necessary if you're writing a module, you don't need them for interactive work
from taskinit import iatool
ia = iatool()

ia.open(imname+".image.tt0")
ia.sethistory(origin='almaimf_cont_imaging',
              history=["{0}: {1}".format(key, val) for key, val in
                       tclean.parameters.items()])
ia.close()
```