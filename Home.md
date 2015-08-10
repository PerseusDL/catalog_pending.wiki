Welcome to the catalog_pending wiki! This wiki will include information regarding how to create new data for the [Perseus Catalog](http://catalog.perseus.org). While all final data for the catalog ultimately resides in the [catalog_data](https://github.com/PerseusDL/catalog_data) repository, all new data that is created for the Perseus catalog is placed in this repository before ingest.  

This repository contains three sub-directories to which data can be added:

* The [mods directory](https://github.com/PerseusDL/catalog_pending/tree/master/mods) includes a list of alphabetic subfolders organized by the name of the author-work in the edition that was cataloged. There is also a Composite Works subfolder that is used for those editions that contain works by more than one author. Within each folder there may be more subfolders or a list of XML files. 
NOTE: This is not a permanent or required structure but rather an organizational convention carried over from earlier cataloging processes.

* The [mads directory](https://github.com/PerseusDL/catalog_pending/tree/master/mads) includes an alphabetical list of sub-folders organized by author name, and each folder contains at least one MADS XML record. If a MARCXML record was downloaded and then converted into MADS in the process of creating the authority record, then the folder will include that record as well.

* The [templates directory](https://github.com/PerseusDL/catalog_pending/tree/master/templates) includes MODS and MADS templates for creating records as well as a CSV file that is currently under development to potentially support the automatic addition of large numbers of editions to the catalog at once by automatically creating MODS records from bibliographic information input into the spreadsheet. An explanatory text file is also included that details the fields in the spreadsheet.

 
