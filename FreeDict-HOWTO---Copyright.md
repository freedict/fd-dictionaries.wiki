---
title: FreeDict HOWTO - Copyright
permalink: /FreeDict_HOWTO_-_original_header/
---

Original Copyright Notice
-------------------------

Copyright (c) 2004-2005 Peter Gossner and Michael Bunk.
Copyright (c) 2016 Sebastian Humenda

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.2 or [any later version](http://www.gnu.org/copyleft/fdl.html) published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.

Permissions are extended to copy and distribute translations of this document into another language, under the above conditions for modified versions, except that this extended permission notice may be included in translations approved by the Free Software Foundation instead of in the original English.

**Local Copies of the GNU Licences**

You may also access the GNU Free Documentation License by accessing manual or info pages on your system:

Try man gfdl, info gfdl, man gpl, info gpl, locate gpl or locate gfdl.

Revision History
----------------

<table border="1" width="100%">
<tr>
<td align="left">
Revision 0.0.0

</td>
<td align="left">
Sun Feb 08 2004

</td>
<td>
</td>
</tr>
<tr>
<td align="left">
Revision 0.0.1

</td>
<td align="left">
Wed Feb 18 2004

</td>
<td align="left">
PG

</td>
</tr>
<tr>
<td align="left" colspan="3">
Some Proofing and checking. Small changes to layout. repair broken internal links.

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.2

</td>
<td align="left">
Sat Feb 21 2004

</td>
<td align="left">
PG

</td>
</tr>
<tr>
<td align="left" colspan="3">
Literal inclusions, and references to The GFDL and GPL2 removed. Some article level

`           divisions moved to Chapter level. Grouped into Parts. XML / SGML sections developed. Editors`
`           section added.`

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.3

</td>
<td align="left">
Wed Mar 24 2004

</td>
<td align="left">
PG, MB

</td>
</tr>
<tr>
<td align="left" colspan="3">
First Patches Applied. Now on Site CVS. Added links for Dictd and Serpento. Cleaned

`           up Index Items. Rewrote manual install locations.`

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.4

</td>
<td align="left">
Sat Jul 03 2004

</td>
<td align="left">
MB

</td>
</tr>
<tr>
<td align="left" colspan="3">
Renamed dict2xml.py into dict2tei.py, added example dictfmt command

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.5

</td>
<td align="left">
Sat Mar 19 2005

</td>
<td align="left">
MB

</td>
</tr>
<tr>
<td align="left" colspan="3">
Added some DocBook style customisations. Most notably the long XML

`       listings now stand out by having a different background. Shortened`
`       TOC (2 levels, no list of examples). Added sections on CVS and Makefile.common,`
`       making the TOC unbalanced. Spellchecked. Extended description of supported`
`       elements in TEI header and entries. The XHTML version now uses a`
`       CSS stylesheet to make usage of a serifless font.`

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.6

</td>
<td align="left">
Sat Apr 15 2005

</td>
<td align="left">
MB

</td>
</tr>
<tr>
<td align="left" colspan="3">
Less chunking. Sections on Build System and Quality/Growing a Dictionary.

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.7

</td>
<td align="left">
Sun Jul 03 2005

</td>
<td align="left">
MB

</td>
</tr>
<tr>
<td align="left" colspan="3">
Added section about bedic platform.

</td>
</tr>
<tr>
<td align="left">
Revision 0.0.8 ([FreeDict Wiki](http://apps.sourceforge.net/mediawiki/freedict/index.php?title=Main_Page)!)

</td>
<td align="left">
Sun Nov 15 2008

</td>
<td align="left">
Piotr

</td>
</tr>
<tr>
<td align="left" colspan="3">
Finished wikifying the HOWTO (with Michael's consent). From now on, the changelog is discontinued; editing history is accessible through the 'history' tab on each page.

</td>
</tr>
</table>
About the document
------------------

This document describes how to build, install and improve FreeDict project dictionaries. It is aimed at developers rather than end users and was written from the point of view of a GNU/Linux based platform. Generally the information should be portable across any open operating system. The approach is reasonably comprehensive. Information is given on installation issues, XML basics, editor selection/setup, developer tools etc.

Epigram
-------

The bait is the means to get the fish where you want it,
catch the fish and you forget the bait.
The snare is the means to get the rabbit where you want it,
catch the rabbit and forget the snare.
Words are the means to get the idea where you want it,
catch on to the idea and you forget about the words.
 Where shall I find a man who forgets about words, and have a word with him?

Chuang Tzu
