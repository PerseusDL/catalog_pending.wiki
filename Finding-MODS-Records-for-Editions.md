## The Library of Congress Catalog
To see if a MODS record already exists for a book to be cataloged, the [Library of Congress (LC) Catalog](http://catalog.loc.gov) is a good place to start, since all bibliographic records include links to full MODS records that can be downloaded.  Each bibliographic record within the LC Catalog (links currently located on the middle left of the screen) allows the downloading of metadata for the record in multiple formats, including MODS.
Consider below the [record](http://lccn.loc.gov/34017135) for a 19th century Teubner edition of Aelian.


![Sample LC Record for Aelian](https://github.com/PerseusDL/catalog_pending/blob/master/doc/img/SampleLCRecord.jpg)

Clicking on the MODS records link allows the user to download a MODS file for the bibliographic record in question.

## The Internet Archive as a Source for MARCXML Records
If there is no bibliographic record for your edition in the LC catalog, another possibility is to find a source for a MARCXML record for a book and then use the [LC’s XSLT stylesheet](http://www.loc.gov/standards/mods/v3/MARC21slim2MODS3-4.xsl) to convert it to MODS.  For example, if a digitized copy of a book is available at the Internet Archive (such as [Volume 2](https://archive.org/details/deanimaliumantur02aeliuoft) of the Aelian series used as the example above), a MARCXML record can be downloaded from the main page for the volume, where it says "Full Catalog Record: MARCXML."


![Image of Text in Internet Archive](https://github.com/PerseusDL/catalog_pending/blob/master/doc/img/InternetArchiveMarcxml.jpg) 

## No MODS or MARCXML to be found?
If no MARCXML or MODS record can be found using either of these or other bibliographic sources, then a MODS record will needs to be created.  A commented [MODS record template](https://github.com/PerseusDL/catalog_pending/blob/master/templates/modsrecord.template.xml) has been developed to assist in creating records for these editions. OCLC's [Worldcat.org](http://worldcat.org) is typically used to verify and in some cases create additional bibliographic information.