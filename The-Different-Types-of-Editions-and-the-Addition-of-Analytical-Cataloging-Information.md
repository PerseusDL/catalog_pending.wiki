The types of editions that have generally been encountered in the process of creating data for the Perseus Catalog have largely fallen into a few different categories, each of which will be defined below, as well as the relevant analytical cataloging steps to be performed. The terminology in this section makes use of some terms as defined by the FRBR (Functional Requirements for Bibliographic Records) Entity-Relationship model such as _work_, _manifestation_, and _expression_, for more on the definition of these terms please go [here](http://archive.ifla.org/VII/s13/frbr/frbr.htm).

## Creating/Enhancing MODS Records for Single _Expression_ of a Work Manifestation

The quickest MODS records to enhance or create are those for digitized volumes that contain one work by one author (such as an edition of a single work by Cicero), where only a single MODS record is needed. These volumes require no `<relatedItem type="constituent">` component records to be added, only the addition of relevant links and work identifiers.   Most reference works as well need only single MODS records. A sample single expression MODS record can be seen [here](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Single-Work-MODS-Record-Example).

## Creating/Enhancing MODS Records for Multiple Work Manifestations

As outlined in a [2008 white paper](http://www.perseus.tufts.edu/publications/PerseusFRBRExperiment.pdf) about the Perseus Catalog, there are essentially five categories of _multiple work manifestations_, which will be briefly outlined below. An example of a single author-multiple works MODS record can be seen [here](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Multiple-Works-MODS-Record-Example).

