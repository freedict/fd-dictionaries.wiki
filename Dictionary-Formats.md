Overview Over File Formats
==========================

This page attempts to give an overview about dictionary formats and a brief
summary on their application. It's not extensive, but might help you getting an
overview about current formats and previously developed projects.

Formats for end users
---------------------


### [Dictd format (used by the Dictd server)](https://en.wikipedia.org/wiki/DICT#DICT_file_format)
- Structure: indexed Headwords linked to a plaintext body
- Used by: [Dict Clients](Dict Clients) and [Dict Servers](Dict Servers), [GoldenDict](GoldenDict.org), GNOME Dictionary

### [StarDict](http://stardict-4.sourceforge.net/)
-   Structure: see http://www.stardict.org/StarDictFileFormat
    -   Supports HTML, XDXF and plain text
-   Used by: [StarDict](http://huzheng.org/stardict/), [GoldenDict](http://goldendict.org/), [GoldenDict by xiaoyifang](https://github.com/xiaoyifang/goldendict), [QStarDict](https://github.com/a-rodin/qstardict), [QDict](https://play.google.com/store/apps/details?id=com.annie.dictionary&hl=en) (Android), [SDCV](http://dushistov.github.io/sdcv/) (command-line)
	- Also see [this list](https://github.com/ilius/pyglossary/blob/master/doc/p/stardict.md#dictionary-applicationstools).

### [Slob](https://github.com/itkach/slob)
- Structure: Slob (sorted list of blobs) is a read-only, compressed data store with dictionary-like interface to look up content by text keys
- Used by: [Aard 2](http://aarddict.org/)


Interchange formats
-------------------


### [TEI](http://www.tei-c.org/Guidelines/P5/)
-   Used by: FreeDict
-   Standardized format for linguistic exchange, see the pages of the [TEI
Group](http://tei-c.org)

## [XDXF](https://github.com/soshial/xdxf_makedict)
-   Aims at providing a common file format for dictionary exchange, similar to
    FreeDict's approach to have a pivot format for dictionary distribution
-   seems inactive

