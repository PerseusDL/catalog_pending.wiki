This MODS record follows the same format as the [Single Author-Multiple Works-Single Volume](https://github.com/PerseusDL/catalog_pending/wiki/Single-Author-Multiple-Works-MODS-Record-Example) with the only major difference being that the `<relatedItem type="constituent">` section include works by four different authors (Antiphon, Antisthenes, Gorgias and Alcidamas).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mods xmlns="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.loc.gov/mods/v3
    http://www.loc.gov/standards/mods/v3/mods-3-2.xsd">
    <titleInfo>
        <title>Orationes et fragmenta</title>
        <subTitle>adivnctis Gorgiae, Antisthenis, Alcidamantis, declamationibvs</subTitle>
    </titleInfo>
    <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
        ns2:href="http://errol.oclc.org/laf/n86-46008.html">
        <namePart>Blass, Friedrich</namePart>
        <namePart type="date">1843-1907</namePart>
        <role>
            <roleTerm authority="marcrelator" type="text">editor</roleTerm>
        </role>
    </name>
    <typeOfResource>text</typeOfResource>
    <originInfo>
        <place>
            <placeTerm type="code" authority="marccountry">gw</placeTerm>
        </place>
        <place>
            <placeTerm type="text">Lipsiae</placeTerm>
        </place>
        <publisher>Tevbneri</publisher>
        <dateIssued>1892</dateIssued>
        <edition>Editio altera correctior</edition>
        <issuance>monographic</issuance>
    </originInfo>
    <language objectPart="text">
        <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
    </language>
    <language objectPart="preface">
        <languageTerm authority="iso639-2b" type="code">lat</languageTerm>
    </language>
    <language objectPart="notes">
        <languageTerm authority="iso639-2b" type="code">lat</languageTerm>
    </language>
    <physicalDescription>
        <form authority="marcform">print</form>
        <extent>xlvii, 212 p. ; 18 cm.</extent>
    </physicalDescription>
    <note type="statement of responsibility">edidit Fridericvs Blass.</note>
    <note>Text in Greek; editorial material in Latin.</note>
    <classification authority="lcc">PA3869</classification>
    <identifier type="lccn">34014777</identifier>
    <identifier type="oclc">62356548</identifier>
    <location>
        <url displayLabel="LC Permalink">http://lccn.loc.gov/34014777</url>
    </location>
    <location>
        <url displayLabel="WorldCat">http://worldcat.org/oclc/62356548</url>
    </location>
    <location>
        <url displayLabel="GoogleBooks">http://books.google.com/books?id=LvfjhLc5pUwC</url>
    </location>
    <location>
        <url displayLabel="Open Content Alliance"
            >http://www.archive.org/details/antiphontisorati00antiuoft</url>
    </location>
    <location>
        <url displayLabel="Open Library"
            >http://www.openlibrary.org/details/antiphontisorati00antiuoft</url>
    </location>
    <relatedItem type="series">
        <titleInfo>
            <title>Bibliotheca scriptorum Graecorum et Romanorum Teubneriana. [S. g.]</title>
        </titleInfo>
        <titleInfo type="abbreviated">
            <title>Teubner</title>
        </titleInfo>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>In Novercam</title>
        </titleInfo>
        <titleInfo type="translated" lang="eng">
            <title>Against the Stepmother for Poisoning</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <identifier type="tlg">0028.001</identifier>
        <part>
            <extent unit="pages">
                <start>1</start>
                <end>11</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA1</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n53/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Tetralogia 1</title>
        </titleInfo>
        <titleInfo type="alternative" lang="eng">
            <title>First Tetralogy</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html                 ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.002</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>12</start>
                <end>29</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA12</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n75/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Tetralogia 2</title>
        </titleInfo>
        <titleInfo type="alternative" lang="eng">
            <title>Second Tetralogy</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html                 ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.003</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>29</start>
                <end>44</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA29</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n109/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Tetralogia 3</title>
        </titleInfo>
        <titleInfo type="alternative" lang="eng">
            <title>Third Tetralogy</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html                 ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.004</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>44</start>
                <end>56</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA44</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n139/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>De caede Herodis</title>
        </titleInfo>
        <titleInfo type="alternative" lang="eng">
            <title>On the murder of Herodes</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html                 ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.005</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>56</start>
                <end>94</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA56</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n163/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>De choreuta</title>
        </titleInfo>
        <titleInfo type="alternative" lang="eng">
            <title>On the choreutes</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html                 ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.006</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>94</start>
                <end>115</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA94</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n239/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Fragmenta</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-101412.html         ">
            <namePart>Antiphon</namePart>
            <namePart type="date">ca. 480-411 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0028.007</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>116</start>
                <end>129</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA116</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n283/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Fragmenta</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n92-70218.html">
            <namePart>Antiphon</namePart>
            <namePart type="termsOfAddress">of Athens</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
            <displayForm>Antiphon Sophistae</displayForm>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">1147.001</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>130</start>
                <end>150</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA130</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n311/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Fragmenta</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n82-106049.html                 ">
            <namePart>Gorgias</namePart>
            <namePart type="termsOfAddress">of Leontini</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0593.003</identifier>
        <tableOfContents>Encomium in Helenam (pg. 150-159) -- Apologia Pro Palamede (pg. 159-174)</tableOfContents>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>150</start>
                <end>174</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA150</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n351/mode/2up</url>
        </location>
        <relatedItem type="constituent">
            <titleInfo>
                <title>Helena</title>
            </titleInfo>
            <titleInfo type="abbreviated">
                <title>Gorg.Hel</title>
            </titleInfo>
            <part>
                <extent unit="pages">
                  <start>150</start>
                  <end>159</end>
              </extent>
            </part>
            <location>
                <url displayLabel="GoogleBooks"
                    >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA150</url>
            </location>
            <location>
                <url displayLabel="Open Content Alliance"
                    >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n351/mode/2up</url>
            </location>
        </relatedItem>
        <relatedItem type="constituent">
            <titleInfo>
                <title>Palamedes</title>
            </titleInfo>
            <titleInfo type="abbreviated">
                <title>Gorg.Pal</title>
            </titleInfo>
            <part>
                <extent unit="pages">
                    <start>159</start>
                    <end>174</end>
                </extent>
            </part>
            <location>
                <url displayLabel="GoogleBooks"
                    >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA159</url>
            </location>
            <location>
                <url displayLabel="Open Content Alliance"
                    >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n369/mode/2up</url>
            </location>
        </relatedItem>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Fragmenta</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-119012.html                 ">
            <namePart>Antisthenes</namePart>
            <namePart type="date">ca. 445-ca. 360 B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0591.001</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>175</start>
                <end>182</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA175</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n401/mode/2up</url>
        </location>
    </relatedItem>
    <relatedItem type="constituent">
        <titleInfo>
            <title>Fragmenta</title>
        </titleInfo>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n87-855622.html                 ">
            <namePart>Alcidamas,</namePart>
            <namePart type="date">4th cent. B.C</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">creator</roleTerm>
            </role>
        </name>
        <name authority="naf" type="personal" xmlns:ns2="http://www.w3.org/1999/xlink"
            ns2:href="http://errol.oclc.org/laf/n86-46008.html">
            <namePart>Blass, Friedrich</namePart>
            <namePart type="date">1843-1907</namePart>
            <role>
                <roleTerm authority="marcrelator" type="text">editor</roleTerm>
            </role>
        </name>
        <identifier type="tlg">0610.001</identifier>
        <language objectPart="text">
            <languageTerm authority="iso639-2b" type="code">grc</languageTerm>
        </language>
        <part>
            <extent unit="pages">
                <start>183</start>
                <end>205</end>
            </extent>
        </part>
        <location>
            <url displayLabel="GoogleBooks"
                >http://books.google.com/books?id=LvfjhLc5pUwC&amp;pg=PA183</url>
        </location>
        <location>
            <url displayLabel="Open Content Alliance"
                >http://www.archive.org/stream/antiphontisorati00antiuoft#page/n417/mode/2up</url>
        </location>
    </relatedItem>
    <recordInfo>
        <recordContentSource authority="marcorg">OCoLC</recordContentSource>
        <recordCreationDate encoding="marc"/>
        <recordChangeDate encoding="iso8601"/>
        <recordIdentifier/>
    </recordInfo>
</mods>
```