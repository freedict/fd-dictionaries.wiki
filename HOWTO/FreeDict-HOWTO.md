This document describes how to build, install and improve FreeDict project dictionaries. It is aimed at developers rather than end users and was written from the point of view of a GNU/Linux based platform. Generally the information should be portable across any open operating system. The approach is reasonably comprehensive. Information is given on installation issues, XML basics, editor selection/setup, developer tools etc.

Please see the [[Copyright|FreeDict-HOWTO-Copyright]] for any licensing issues.

Table of Contents
-----------------

-   [[Introduction|FreeDict-HOWTO---Introduction]]
-   Part I. Basic Requirements

    This part describes the basic requirements for inclusion in the FreeDict Project. Before we can accept a dictionary, we ask that it meets a common set of specifications. This section gives an overview of those requirements. Essentially, a dictionary must meet clear copyright and licensing guidelines and must be presented in a particular XML format.

    <!-- careful, the dashes are not the ascii hypens, but some unicode dash; otherwise GitHub will swallow them -->
    -   [[1. Licensing And Copyright|FreeDict-HOWTO-–-Licensing-And-Copyright]]
    -   [[2. XML Markup|FreeDict HOWTO – XML Markup]]
    -   [[3. Unicode|FreeDict-HOWTO-–-Unicode]]
-   Part II. Constructing a translating dictionary
    -   [[4. Installing the TEI DTDs|FreeDict-HOWTO-–-Installing-the-TEI-DTDs]]
    -   [[5. Writing a FreeDict Dictionary|FreeDict-HOWTO-–-Writing-A-FreeDict-Dictionary]]
    -   [[6. Writing Text Encoding Initiative XML Files|FreeDict-HOWTO-–-Writing-Text-Encoding-Initiative-XML-Files]]
    -   [[7. Importing A Dictionary from the `.dict` Format|FreeDict-HOWTO-–-Importing-A-Dictionary-From-The-.dict-Format]]

-   Part III. FreeDict Build System and Submitting New Dictionaries

    As soon as you have got a dictionary database fulfilling the requirements
    for inclusion into FreeDict, you can read now about the steps and
    background to get your dictionary into FreeDict.

    -   [[8. FreeDict Build System|FreeDict-HOWTO-–-FreeDict-Build-System]]
    -   [[9. Project Structure, VCS, Bugs And More|FreeDict-HOWTO-–-Project-Structure,-VCS,-Bugs-And-More]]
-   Part IV. Developer's toolkit

    <small>Here we outline the tools needed or useful for building, editing and maintaining translating dictionaries.</small>

    <small>Most scripts and stylesheets mentioned in the following chapters can be found in the [tools module in the Git repository](http://github.com/freedict/fd-dictionaries/tree/master/tools) of the FreeDict project.</small>

    -   [[10. Editing TEI XML|FreeDict-HOWTO-–-Editing-TEI-XML]]
    -   [[11. Validating TEI Dictionaries|FreeDict-HOWTO-–-Validating-TEI-Dictionaries]]
    -   [[12. Stylesheets|FreeDict-HOWTO-–-Stylesheets]]
-   Obsolete:

    This/these chapter(s) are obsolete and need to be rewritten or removed:

    -   [13. Supported And Unsupported Platforms](FreeDict_HOWTO_-_13)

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

