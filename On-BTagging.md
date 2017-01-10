Jet.BTag outputs values from 0 to 7, which when converted to binary reads as follows:

Bit 0 = loose

Bit 1 = medium

Bit 2 = tight


Relevant source code/delphes card:

https://github.com/delphes/delphes/blob/master/cards/CMS_PhaseII/CMS_PhaseII_Substructure_PIX4022_0PU.tcl#L1360-L1478

In order to access each bit you can follow instructions here (simple C bit manipulation):

https://cp3.irmp.ucl.ac.be/projects/delphes/wiki/WorkBook/Modules#BTagging

