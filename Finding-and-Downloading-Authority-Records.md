Every author that is part of the Perseus Catalog also has an authority record that is available for download as a MADS record from the [mads directory](https://github.com/PerseusDL/catalog_data/tree/master/mads) in catalog_data.
When a new (e.g. un-cataloged) author is identified in the process of cataloging a new edition, however, an authority record will need to be either downloaded and enhanced or created for them. This section provides an overview of the basic steps involved in determining if there is an existing authority record and how to download it.

## Identify author of a work and determine if there is an authority record.

Due to the ever ongoing expansion of the [VIAF](http://viaf.org) and the Authors-Abbreviations-Editions spreadsheet lists of [Greek](https://docs.google.com/spreadsheet/ccc?key=0AiS4pE-JCYwydC1lcmZ6akE2MEpqM1ZmQXBRbHNzenc#gid=1) and [Latin](https://docs.google.com/spreadsheets/d/1RHN6KBulDGbpKATLU6PtwU4o5xVsaBB6xbQRtKjMyWE/edit#gid=0) authors, it is often a fairly quick task to identify many authors of works as well as if they have an authority record.   Searching the spreadsheet can be a useful first step because it will also provide a link to the authority record if one has already been found as well as a list of the author's identified works and their canonical identifiers.

If the author of a work is not found on this spreadsheet, this does not mean that they do not have an authority record or work identifiers, simply that they were not included in one of the reference works used to generate this list of authors and editions.  The author may be found in either the TLG, PHI or some other canon depending on the nature of the work being cataloged. The relevant canon (depending on the language of the author) should be searched to determine the existence of work identifiers. In addition, the presence of an author in one of the work canons does not guarantee the existence of an authority record. In some cases, authors have had authority records in the VIAF without work identifiers in a standard canon and the reverse has been true many times as well.

If an author’s name cannot be found in either the VIAF or the Library of Congress Name Authority File (LCNAF) [linked data service](http://id.loc.gov/), then it is assumed that there is not a publicly available authority record for this author and one must be created. 

## Download MARCXML or MADS record for author 

For authors with records in the LCNAF, MADS records can simply be downloaded from the permanent authority record page.  For example, the [authority record](http://id.loc.gov/authorities/names/n79086888) for Herodotus below includes a list of “Alternate Formats” at the bottom that can be downloaded, one of which is a MADS record. 

![Image of Authority Record for Herodotus in LC Linked Data Service](https://github.com/PerseusDL/catalog_pending/blob/master/doc/img/Herodotus.jpg)

While the use of VIAF is preferable in that there are more name variants and information in the record due to the aggregation of multiple authority files, only MARCXML records are available for download.  The authority record page for [Herodotus](http://viaf.org/viaf/100225976/) below has an expandable tab at the bottom labeled “Record Views.” 

![An image of the authority record for Herodotus in the VIAF](https://github.com/PerseusDL/catalog_pending/blob/master/doc/img/HerodotusVIAF.jpg)

Clicking on the MARC-21 record link takes the user to a MARCXML version of the authority record that can then be downloaded. These files can then be converted to MADS using the [LC’s XSLT Stylesheet](http://www.loc.gov/standards/marcxml/xslt/MARC21slim2MADS.xsl).

All new MADS files are then saved alphabetically under an individual author name folder created in the [mads directory](https://github.com/PerseusDL/catalog_pending/tree/master/mads) in catalog_pending. 

For the next steps on enhancing the MADS record that you have downloaded, go [here](https://github.com/PerseusDL/catalog_pending/wiki/Creation-of-MADS-Records-and-General-Enhancement-of-All-Authority-Records).

