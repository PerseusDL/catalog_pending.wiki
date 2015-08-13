The types of editions that have generally been encountered in the process of creating data for the Perseus Catalog have largely fallen into a few different categories, each of which will be defined below, as well as the relevant analytical cataloging steps to be performed. The terminology in this section makes use of some terms as defined by the FRBR (Functional Requirements for Bibliographic Records) Entity-Relationship model such as _work_, _manifestation_, and _expression_, for more on the definition of these terms please go [here](http://archive.ifla.org/VII/s13/frbr/frbr.htm).

## Creating/Enhancing MODS Records for **Single Expression of a Work** Manifestation

### 1. Single Volume-Single Author-Single Expression of a Single Work
The quickest MODS records to enhance or create are those for individual volumes that contain **one work** by **one author** (such as an edition of a single work by Cicero), where only a **single MODS record** is needed. These volumes require no `<relatedItem type="constituent">` component records to be added, only the addition of relevant digital manifestation links and a work identifier.   Most reference works as well need only single MODS records. A sample single expression of a work in a single volume MODS record can be seen [here](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Single-Work-MODS-Record-Example).

### 2. Multiple Volumes-Single Author-Single Expression of a Single Work
Examples of this type of edition include **multi-volume** expressions of **single works** by **single authors** such as Livy (_Ab Urbe Condita_) and Thucydides (_Historiae_). 

**Individual MODS records** are created for each volume (in order to represent the extent of the work included in each volume (e.g. Books VI-X), varying publication dates, and links to the individual digitized volumes), each will contain the unique work identifier, but all of these MODS records are then saved within a top level **modsCollection** file and each MODS record will use the top level ID attribute to indicate the volume number (e.g. mods1, mods2, etc..). For an example, see [here](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Single-Work-Multiple-Volumes-modsCollection-Record-Example). The final modsCollection file can then be saved in the individual author directory in catalog_pending.

## Creating/Enhancing MODS Records for **Multiple Work** Manifestations

As outlined in a [2008 white paper](http://www.perseus.tufts.edu/publications/PerseusFRBRExperiment.pdf) about the Perseus Catalog, there are essentially four categories of _multiple work manifestations_, which will be briefly outlined below. 

###  1. Single Volume-Single Author-Multiple Expressions of Multiple Works
An example is a **single volume** containing multiple works by **one author **(e.g. several orations by Cicero or several plays by Euripides). For volumes such as these, **a single MODS record** is created in the individual author directory in catalog_pending that includes `<relatedItem type="constituent">` **component records** for each individual work, with the addition of relevant work identifiers, page numbers and online links. 
For an example, go [here](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Multiple-Works-MODS-Record-Example).

### 2. Single Volume-Multiple Authors-Multiple Expressions of Multiple Works
This type of edition is represented by **single-volume **publications that contains works by **several different authors**, such as the orations of 3 different Greek authors, and can include fairly large single volume anthologies such as the _Oxford Book of Latin Verse_.  For these kinds of volumes, a **single MODS record** is created with `<relatedItem type="constituent">` **component records** created **within** this same MODS record for each author-work entry, such as this [example](https://github.com/PerseusDL/catalog_pending/wiki/Multiple-Authors-Multiple-Works-Single-Volume-MODS-Record-Example). This file would then be saved in the Composite Records directory of catalog_pending in Github.

### 3. Multiple Volumes-Single Author-Multiple Expressions of Multiple Works
Examples of this type of series include the tragedies or orations of a single author (such as Seneca, Cicero, Euripides, etc.) published across **several volumes**.  As with Category 2, **individual MODS records** are created for each volume of the series, with `<relatedItem type="constituent">` _component records_ created **within** each MODS volume record for each **individual** work by the author. The resulting MODS files can then be saved in the individual author directory in catalog_pending.

### 4. Multiple Volumes-Multiple Authors-Multiple Expressions of Multiple Works
This type of series represents the most time consuming and difficult to catalog, since examples such as the five-volume _Fragmenta Historica Graeca_ can contain hundreds of individual works by different authors.  For series such as this, **individual MODS records** are created for each volume with `<relatedItem type="constituent">` component records created for all of the contained works.  This file would then be saved in the Composite Records directory of catalog_pending in Github.

