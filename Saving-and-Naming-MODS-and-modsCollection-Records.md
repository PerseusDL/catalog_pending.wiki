The MODS records available from the LC and other sources can be for either _individual volumes_ or for _multi-volume series_ (as with the bibliographic record for Aelian found [here](http://lccn.loc.gov/34017135)).  

## Creating MODS Records for Multi-Volume Editions
In the case of multi-volume MODS editions, individual MODS records are created for each _separate_ volume and then are saved as a modsCollection file, as the goal has been to create bibliographic records that contain individual work level information with page numbers and links to online manifestations.  The inclusion of all MODS files into one modsCollection file for an entire edition is a recent development due to the fact that the 1:1 creation of MODS records for each digitized volume has led to an extremely high volume of CTS-URNs (especially with authors such as Thucydides and Livy, whose works tends to be published in large multiple volume editions), where ideally one CTS-URN should stand for only one edition. 

There is ongoing work to consolidate the large number of multi-volume editions into a single modsCollection file, assigning the same CTS-URN to each MODS file and identifying them all through use of a top level ID attribute numerically, such as mods1, mods2, etc. All modsCollection files that are created are currently saved under the name of the author in catalog_pending.

## Creating MODS Records for Single-Volume Editions
MODS records for single volumes that contain works by only one author are currently being saved in the MODS folder in catalog_pending under individual author name folders.  

## Creating MODS records for Composite Works
MODS records for composite works (single or multi-volume editions that contain several works by different authors such as the Anthologia Graeca of Poetae Latini Minores) are currently being saved in Composite Works folder in catalog_pending.
