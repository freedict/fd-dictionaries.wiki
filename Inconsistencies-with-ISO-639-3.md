---
title: Inconsistencies with ISO 639-3
permalink: /Inconsistencies_with_ISO_639-3/
---

Inconsistencies between symbols used by Freedict and those of ISO 639-3
-----------------------------------------------------------------------

Cf. <http://www.sil.org/iso639-3/codes.asp>

### pointing at the wrong languages

-   iri is Irigwe, not Irish. Irish is gle
-   sco is Scots, not Gaelic (gla)
-   cro is Crow, not Croatian (hrv)

### misnamed

-   scr doesn't exist on the ISO list, Serbo-Croat (considered a macrolanguage over S/C/B) is hbs; Serbian is srp.

### ISO 639-2 bibliographic instead of terminological

-   Czech is ces, not cze (cze is the bibliographic variant of 639-2)
-   slo is the bibliographic (639-2) variant of Slovak, 639-3 code is slk
-   wel is the bibliographic 639-2 variant of Welsh, 639-3 code is cym

### wrong scope

-   swa is for "General Swahili", whereas Kiswahili (Tanzanian/Kenyan/etc., as opposed to Congo) is swh
-   Arabic: ara is for macrolanguage ("Generic Arabic"), arb is for Standard Arabic (which of them do we have?)
-   we have quite a lot of kur, which points at Kurdish as a macrolanguage that divides into ckb (Central), kmr (Northern) and sdh (Southern)

Implementation problems
-----------------------

-   Michael says that the Freedict build system, and the CVS-to-xml@freedict.org conversion do not support names other than `lg1-lg2.tei`. That is of course basically a bash, maybe Perl issue, solvable.

