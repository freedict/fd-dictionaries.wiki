FreeDict API
============

The FreeDict API is a generated file with information about the available
dictionaries in FreeDict. It contains information such as the size, the edition, available releases (with download links) and other useful information.
It is used for FreeDict's web site, but can be used from other
projects too.

One example application could be a dictionary program, which could provide a
continously updated view on all available dictionaries. It can be also used for
upgrading already installed dictionaries by watching for new releases.

The API file can be retrieved from <https://freedict.org/freedict-database.xml>.
The following sections will explain through the general structure of this file.

Document Structure
------------------

The XML file is encoded in UTF-8 and contains a root Element called
`FreeDictDatabase`. The dictionaries are listed below this elements in
`Dictionary` nodes. Each `Dictionary` may additionally contain `Release` nodes.

### Dictionary

The dictionary element represents one source dictionary from FreeDict. It is
independent from the underlying format (in fact, all dictionaries are encoded in
TEI XML). A dictionary is identified by its name (attribute `name`), which is a
hyphen-separated string of  two
[ISO 639](https://en.wikipedia.org/wiki/Lists_of_ISO_639_codes) codes. For
instance, the Latin-German dictionary would be identified by `name="lat-deu".
All other attributes are listed below.



**<span id="dict_attributes">Attribute Overview</span>**

| name  			| Required | Explanation |
| ----------------- | -------- | ------------- |
| headwords         | yes      | number of headwords in the dictionary |
| edition           | yes      | version number in the format release.major.minor, major and minor are optional, but must be separated by a dot |
| date              | yes      | date in the format year-month-day (year 4 digits, month 2 digits, day 2 digits) |
| maintainer        | yes      | name of the maintainer or a String like "FreeDict - no maintainer assigned" |
| maintainer email  | no       | email address of maintainer; might be escaped |
| status            | no       | the state of the dictionary, e.g. "too small" or "big enough to be useful" |
| source URL 		| no       | link to the upstream project, if applicable |


### Release

Each dictionary may have one or more releases. Each release has multiple,
required attributes, listed in the table below.

| name  			| Explanation                                           |
| ----------------- | ----------------------------------------------------- |
| platform          | target platform, e.g. dict-tgz for a file intended for the dict server in a TGZ archive |
| version           | same format as `edition` of the Dictionary node, see [overview table](#dict_attributes) |
| date              | same format as for the Dictionary node, see [overview table](#dict_attributes) |
| date              | yes      | date in the format year-month-day (year 4 digits, month 2 digits, day 2 digits) |
| size              | size of the download, in bytes                        |
| URL 		        | download link |


Validation / Schema
-------------------

The API is build on a [RELAX NG schema,](https://en.wikipedia.org/wiki/RELAX_NG)
which allows for validation of the produced XML file. It is located in the git
repository at
<https://github.com/freedict/fd-dictionaries/blob/master/freedict-database.rng>. If you compiled the latest API file using "make api" from the
tools directory, you can use `make api-validation` to execute the validation.

