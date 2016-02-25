# The Cataloging Process: In a Nutshell

This list briefly outlines the steps involved in creating new data for the Perseus Catalog, further details of which will each be outlined in separate sections of the wiki. The ability to add, edit, or delete data in this repository requires permission currently. It will also require the user to clone a local copy of catalog_pending and then commit their changes to Github either using the command line or through an intermediate tool such as Eclipse, SourceTree, etc. If you aren't one for lists, there is also an [interactive flowchart](http://catalog.perseus.tufts.edu/PerseusCatalogDataCreation.html) available that takes you through the steps with links to the appropriate resources.

The various sections of this wiki as well as this overview assumes an understanding of some basic terms and acronyms including MODS, MADS, FRBR, TLG, PHI, CITE, CTS URNs, etc, For more information on any of these terms, please see the Perseus Catalog Blog’s list of [handy definitions](http://sites.tufts.edu/perseuscatalog/documentation/user-guide/definitions-of-terms/). 

## Outline of Steps To Follow in Creating New Data

1. Identify an edition to be added to the [Perseus Catalog](http://catalog.perseus.org). 

2. [Search the Perseus Catalog](https://github.com/PerseusDL/catalog_pending/wiki/Searching-the-Catalog-to-Check-on-the-Status-of-an-Edition-Author-Work) to make sure the edition in question has not already been cataloged, if it has, add the new URL for the new digital version to the existing record in the [catalog_data](https://github.com/PerseusDL/catalog_data) repository (see the [catalog_data wiki](https://github.com/PerseusDL/catalog_data/wiki/Editing-the-MODS-and-MADS-data) for more information on this process).

 _Note:  If an edition is not found in the Perseus Catalog, it is still possible that it may have been cataloged but is not yet in the live catalog. Check the [catalog_pending](https://github.com/PerseusDL/catalog_pending) repository on Github as a final step._

3. [Determine](https://github.com/PerseusDL/catalog_pending/wiki/Finding-MODS-Records-for-Editions) if there is a [MODS record](http://www.loc.gov/standards/mods/) for the edition already available through the [Library of Congress catalog](http://catalog.loc.gov) or other potential sources.

4. [Download MODS record](https://github.com/PerseusDL/catalog_pending/wiki/Finding-MODS-Records-for-Editions) from relevant location if available for enhancing. If no pre-existing record is already available, create a MODS record using the following [template](https://github.com/PerseusDL/catalog_pending/blob/master/templates/modsrecord.template.xml).

5. [Save all files](https://github.com/PerseusDL/catalog_pending/wiki/Saving-and-Naming-MODS-and-modsCollection-Records) to their relevant locations in your local copy of catalog_pending.

6. [Enhance MODS record](https://github.com/PerseusDL/catalog_pending/wiki/General-Enhancements-to--MODS-records) with appropriate additional information and add [analytical cataloging information](https://github.com/PerseusDL/catalog_pending/wiki/The-Different-Types-of-Editions-and-the-Addition-of-Analytical-Cataloging-Information) depending on the category of volume (such as the creation of `<relatedItem type="constituent"> `subrecords for multiple authors and or works in the edition).

7. For authors that are already in the Perseus catalog, no authority record needs to be downloaded and nothing more needs to be done in terms of this author as the system will automatically add the work identifier of the new work to the relevant authority record upon ingest into catalog_data and update the CiteCollections [author table](http://catalog.perseus.org/cite-collections/authors).

8. For each **new author** identified (new as in there is no authority record for them already in the catalog) in the edition, you will need to take one of the following steps:  
*[Download](https://github.com/PerseusDL/catalog_pending/wiki/Finding-and-Downloading-Authority-Records) and enhance a [MADS authority record](http://www.loc.gov/standards/mads/) from the [Library of Congress Name Authority File (LCNAF) Linked Data service](http://www.loc.gov/standards/mads/).  
*If the author isn't in LCNAF, search for the author in the the [Virtual International Authority File (VIAF)](http://viaf.org) and download a MARCXML record which can then be converted to MADS using the [LC’s XSLT stylesheet](http://www.loc.gov/standards/marcxml/xslt/MARC21slim2MADS.xsl).  
*If no authority record can be identified, [create one](https://github.com/PerseusDL/catalog_pending/wiki/Creation-of-MADS-Records-and-General-Enhancement-of-All-Authority-Records) using the [MADS template](https://github.com/PerseusDL/catalog_pending/blob/master/templates/madsauthorrecordtemplate.xml).

9. Search for [**work identifiers**](https://github.com/PerseusDL/catalog_pending/wiki/CTS-URNs-and-Work-Identifiers:-Overview-and-Perseus-Catalog-Usage) for each author-work contained within the edition.  
*If you are cataloging a work that already has versions in the Perseus catalog, simply use the appropriate identifier for the work and a CTS URN and version number will be generated automatically.  
*If no work identifier can be identified for a Latin author-work using canons such as the [Packard Humanities Institute(PHI)](http://latin.packhum.org/index) or STOA, create one and add it to the STOA Registry of Latin Literature.  
*If no work identifier can be identified for a Greek work using the [Thesaurus Linguae Graecae (TLG) Canon](http://www.tlg.uci.edu/canon/fontsel), use tlg-author name as a placeholder to identify this author for a growing list of Greek fragmentary and unknown authors that need identifiers.

10. If the new author-work has been chosen from the Authors-Abbreviation-Editions spreadsheet [List of Standard Editions](https://docs.google.com/spreadsheets/d/1RHN6KBulDGbpKATLU6PtwU4o5xVsaBB6xbQRtKjMyWE/edit#gid=4), update the relevant information such as its cataloging status.

11. Push the final files out to Github catalog_pending repository.

12. Celebrate end of cataloging process with a chocolate bar. Repeat (eating of the chocolate bar that is).
