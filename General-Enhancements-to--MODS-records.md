After a MODS record has been saved in the appropriate directory, the level and type of cataloging that occurs depends on the type of volume, further described [here](https://github.com/PerseusDL/catalog_pending/wiki/The-Different-Types-of-Editions-and-the-Addition-of-Analytical-Cataloging-Information). However, there are several types of information that are typically added to all MODS records. 

## Fixing Errors in the Original Catalog Record

Since many MODS records in the LC were automatically created from MARC records that had not been updated in many years, a number of standard items are checked to see if they need correction, including:

* Language mis-identification or need for addition of language information (such as Latin editions having been cataloged as being in Italian).
* Addition of series information if missing (e.g. Teubner, OCT, Loeb, Bude, etc.)
* Correction of title fields (separating out the statement of responsibility).

## Enhancements Added to MODS Records (where relevant)
* Links to online URLs (to linked data representations as of Fall 2012) for author and editor names in [VIAF](http://viaf.org) and the [LCNAF Linked Data Service](http://id.loc.gov)
* Addition of unique work identifiers for each work within the edition from various canons (PHI, TLG, STOA), which can be either found in the [Authors-Abbreviations-Editions](https://docs.google.com/spreadsheets/d/1RHN6KBulDGbpKATLU6PtwU4o5xVsaBB6xbQRtKjMyWE/edit?usp=sharing) spreadsheet (or looked up in the appropriate [PHI](http://latin.packhum.org/index) or [TLG](http://www.tlg.uci.edu/canon/fontsel) canon). If no work identifier can be found, in some cases ad-hoc processes have been developed to support the creation of a work identifier and thus support the creation of [CTS URNs](https://github.com/PerseusDL/catalog_pending/wiki/CTS-URNs-and-Work-Identifiers:-Overview-and-Perseus-Catalog-Usage) 
* Addition of related work identifiers (for example, a cataloged work by Aristarchus of Samothrace, a scholia on Homer, has two identifiers encoded: `<identifier type="tlg">1767.001</identifier>` its own work identifier) as well as `<identifier type="tlg" displayLabel="isScholiaTo">0012.001</identifier>` the work identifier for Homer’s _Iliad_).
* Creation of structured analytical cataloging data where relevant (full lists of contained works and authors in structured XML) using the MODS element `<relatedItem type="constituent">`.
* Links to online _bibliographic records_ ([Worldcat.org](http://worldcat.org), [LC Permalink](http://lccn.loc.gov/lccnperm-faq.html), [Open Library](http://openlibrary.org))
* Links to online _digitized books_ with exact _page level linking_ to individual works ([GoogleBooks](http://books.google.com), [Internet Archive](http://www.archive.org), [HathiTrust](http://www.hathitrust.org), SLUB, etc.). For more on how to create exact page level links in these various digital libraries, go [here](https://github.com/PerseusDL/catalog_pending/wiki/Creating-Page-Level-Links-to-Digitized-Books).
 
