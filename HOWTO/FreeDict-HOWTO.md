This document describes how to build, install and improve FreeDict project dictionaries. It is aimed at developers rather than end users and was written from the point of view of a GNU/Linux based platform. Generally the information should be portable across any unix-alike operating system. The approach is reasonably comprehensive. Information is given on installation issues, XML basics, editor selection/setup, developer tools etc.

This documentation is meant to be queried in order. In particular, chapters that
the reader is familiar with, can be skipped.

Please see the [[Copyright|FreeDict-HOWTO-Copyright]] for licencing information.

Table of Contents
-----------------

-   [[Introduction|FreeDict-HOWTO---Introduction]]
-   Part I. Basic Requirements

    This part describes the basic requirements for inclusion in the FreeDict Project. Before we can accept a dictionary, we ask that it meets a common set of specifications. This section gives an overview of those requirements. Essentially, a dictionary must meet clear copyright and licensing guidelines and must be presented in a particular XML format.

    <!-- careful, the dashes are not the ascii hyphens, but some unicode dash; otherwise GitHub will swallow them -->
    -   [[1. Licensing And Copyright|FreeDict-HOWTO-–-Licensing-And-Copyright]]
    -   [[2. XML Markup|FreeDict HOWTO – XML Markup]]
    -   [[3. Unicode|FreeDict-HOWTO-–-Unicode]]
-   Part II. Constructing a translating dictionary
    -   [[4. Writing a FreeDict Dictionary|FreeDict-HOWTO-–-Writing-A-FreeDict-Dictionary]]
    -   [[5. Writing Text Encoding Initiative XML Files|FreeDict-HOWTO-–-Writing-Text-Encoding-Initiative-XML-Files]]
    -   [[6. Importing A Dictionary from the `.dict` Format|FreeDict-HOWTO-–-Importing-A-Dictionary-From-The-.dict-Format]]

-   Part III. FreeDict Build System and Submitting New Dictionaries

    As soon as you have got a dictionary database fulfilling the requirements
    for inclusion into FreeDict, you can read now about the steps and
    background to get your dictionary into FreeDict.

    -   [[7. FreeDict Build System|FreeDict-HOWTO-–-FreeDict-Build-System]]
    -   [[8. Project Structure, VCS, Bugs And More|FreeDict-HOWTO-–-Project-Structure,-VCS,-Bugs-And-More]]
-   Part IV. Developer's toolkit

    This part discusses building, editing and maintaining translating dictionaries.
    The scripts and stylesheets mentioned in the following chapters can be found in the [tools Git repository](https://github.com/freedict/tools) of the FreeDict project.

    -   [[9. Editing TEI XML|FreeDict-HOWTO-–-Editing-TEI-XML]]
    -   [[10. Validating TEI Dictionaries|FreeDict-HOWTO-–-Validating-TEI-Dictionaries]]
    -   [[11. Stylesheets|FreeDict-HOWTO-–-Stylesheets]]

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

