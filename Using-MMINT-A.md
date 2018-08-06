# Setting Up MMINT-A
MMINT-A comprises a set of extensions to MMINT, viz.:
* A safety case metamodel (and accompanying editor)
* Safety case slicers for propagating change impact
* A workflow for performing change impact assessment on the system models
* The complete safety case change impact assessment workflow

The metamodel and slicers are automatically incorporated into MMINT, and thus do not require further action from the user. However, the workflows must still be incorporated into MMINT, the instructions for which are as follows:
1. Go to https://github.com/nlsfung/MMINT_Examples/tree/assure18 
1. Download the MMINTA directory into MMINT's runtime Eclipse directory.
1. [Start up MMINT](https://github.com/nlsfung/MMINT/wiki/Using-MMINT#starting-up).
1. Import the MMINTA project.
1. [Add to the Type MID](https://github.com/nlsfung/MMINT/wiki/Using-MMINT#registering-new-workflows) the workflows:
    * SliceStep_MMINTA.mid
    * Slice_MMINTA.mid
    * SafetyCaseImpact.mid.

# Preparing the Assessment
*To be completed.*

# Performing the Assessment
*To be completed.*