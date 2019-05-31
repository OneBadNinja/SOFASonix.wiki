SOFASonix is packaged with a Templates folder for quickly generating SOFA files for each of the supported conventions. Each script clarifies which parameters are mandatory and the required dimensions for Double or String variables. An example template is shown below for the GeneralFIR convention.

```python
from SOFASonix import SOFAFile
import numpy as np

"""
=============================== Initial Config ================================
"""

# Create SOFAFile object with the latest GeneralFIR convention
sofa = SOFAFile("GeneralFIR")

# Set dimensions
sofa._M = 100
sofa._N = 1024
sofa._R = 2
sofa._E = 4

# View parameters of convention
sofa.view()


"""
=============================== Attributes ====================================
"""

# ----- Mandatory attributes -----
sofa.GLOBAL_AuthorContact = ""
sofa.GLOBAL_Comment = ""
sofa.GLOBAL_License = "No license provided, ask the author for permission"
sofa.GLOBAL_Organization = ""
sofa.GLOBAL_RoomType = "free field"
sofa.GLOBAL_DateCreated = "2019-05-31 18:53:04"
sofa.GLOBAL_DateModified = "2019-05-31 18:53:04"
sofa.GLOBAL_Title = ""
sofa.ListenerPosition_Type = "cartesian"
sofa.ListenerPosition_Units = "metre"
sofa.ReceiverPosition_Type = "cartesian"
sofa.ReceiverPosition_Units = "metre"
sofa.SourcePosition_Type = "spherical"
sofa.SourcePosition_Units = "degree, degree, metre"
sofa.EmitterPosition_Type = "cartesian"
sofa.EmitterPosition_Units = "metre"
sofa.Data_SamplingRate_Units = "hertz"

# ----- Non-Mandatory attributes -----
sofa.GLOBAL_ApplicationName = ""
sofa.GLOBAL_ApplicationVersion = ""
sofa.GLOBAL_History = ""
sofa.GLOBAL_References = ""
sofa.GLOBAL_Origin = ""


"""
=============================== Double Variables ==============================
"""

# ----- Mandatory double variables -----

# Needs dimensions IC or MC
sofa.ListenerPosition = np.zeros(1)

# Needs dimensions rCI or rCM
sofa.ReceiverPosition = np.zeros(1)

# Needs dimensions IC or MC
sofa.SourcePosition = np.zeros(1)

# Needs dimensions eCI or eCM
sofa.EmitterPosition = np.zeros(1)

# Needs dimensions mRn
sofa.Data_IR = np.zeros(1)

# Needs dimensions I
sofa.Data_SamplingRate = np.zeros(1)

# Needs dimensions IR or MR
sofa.Data_Delay = np.zeros(1)

# ----- Non-mandatory double variables -----


"""
=============================== Export ========================================
"""

# Save file upon completion
sofa.export("filename")

```