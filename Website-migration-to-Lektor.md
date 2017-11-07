This page collects some guidance about how to set up a first static website using [Lektor](https://github.com/lektor/lektor) and how to integrate `gettext` translations with the [lektor-i18n plugin](https://github.com/numericube/lektor-i18n-plugin). This is by no means final and is primarily aimed at warming everybody up with the tools and getting a first working build.

# Prerequisites

Install the following packages on the system where you want to build the website:
* Lektor and its dependencies, most notably Python 3(?)
* [`python-babel`](https://github.com/python-babel/babel)

If you want to host the website and look at it in the browser, you will need a HTTP server as well. Take whichever you prefer.

# Tutorial: Initial project setup

## Creating the Lektor-specific folder structure

The first step to set up any Lektor project is to `cd` your way into the folder where you want to create the project, and then invoke:

```bash
lektor quickstart
```

This step is interactive and creates a subfolder in `pwd` with the project name given during the interactive process. *Note: For the sake of this tutorial, say yes when it asks to create a default blog in the project. This will have to be done differently in the future, but it is easier to understand how everything fits together at the beginning.*

Go into the newly created subdirectory with `cd`. I will from now on refer to this as `$LEKTOR_PROJECT_ROOT`.

## `lektor-i18n` plugin-specific configuration

Execute the following commands:

```bash
export LEKTOR_PROJECT_ROOT=$(pwd)    # Optional, but makes the tutorial coherent.
lektor plugins add lektor-i18n       # Adds the lektor-i18n plugin to the .lektorproject file.
mkdir i18n                           # The .pot file, and .po files and LC_MESSAGES end up in here.
mkdir configs                        # For the plugin configuration file.
```

Now you will need to adjust the content of some files:

Create `"$LEKTOR_PROJECT_ROOT"/configs/i18n.ini` and put three lines in there, describing (1) the language of the original content, (2) the available translation languages, and (3) the just created directory for the .pot and .po files (relative to `$LEKTOR_PROJECT_ROOT`).

Example for `"$LEKTOR_PROJECT_ROOT"/configs/i18n.ini` (modify accordingly)
```ini
content = en
translations = da,de
i18npath = i18n
```

## Lektor alternatives/locale configuration

Now edit the `.lektorproject` file in `"$LEKTOR_PROJECT_ROOT"`. This file contains some locale information for Lektor itself. Lektor already has some infrastructure for translations, where you can have multiple ["alternatives"](https://www.getlektor.com/docs/content/alts/) (*side note: I think they called it that just so when you search for Lektor alternatives on google, you still get Lektor as the first hit*) of the same page in different languages. The `lektor-i18n` plugin makes use this system, but it automatically generates these alternative pages based on the translations in the .po files.

Example for `"$LEKTOR_PROJECT_ROOT"/*.lektorproject` (modify accordingly)
```ini
[project]
name = momo

[packages]
lektor-i18n = 0.2

[alternatives.en]
name = English
primary = yes
locale = en_US

[alternatives.da]
name = Danish
url_prefix = /da/
locale = da

[alternatives.de]
name = German
url_prefix = /de/
locale = de
```

*Note: this file should of course have as many "alternatives" sections as there are languages in the `translations` variable in `"$LEKTOR_PROJECT_ROOT"/configs/i18n.ini`.*

## Marking the translatable parts of the website

Now as a next step, we must mark all the strings that `lektor-i18n` should care about, i.e. which parts of the website should be translated. For this, mark all translatable fields in any of the `.ini` files inside `"$LEKTOR_PROJECT_ROOT"/models/` with an additional `translate = True`.

**Usage note**: If you are unsure about the exact name of the field and in which `.ini` file to find it, you can open the respective `.html` file from `"$LEKTOR_PROJECT_ROOT"/templates/`, and take the name of the field from the template. The field names in the html templates are in [jinja](https://github.com/pallets/jinja) syntax and refer to field definitions in the `"$LEKTOR_PROJECT_ROOT"/models/` folder, and the concrete values which replace the placeholders are taken from the `"$LEKTOR_PROJECT_ROOT"/content/` folder.

**Example**: the variable `{{ this.title }}` in line 3 of `"$LEKTOR_PROJECT_ROOT"/templates/blog-post.html` is defined by the `[fields.title]` section of `"$LEKTOR_PROJECT_ROOT"/models/blog-post.ini` and the actual content which will be replaced in this case can be found in the `title` variable of `"$LEKTOR_PROJECT_ROOT"/content/blog/first-post/contents.lr`.

## Generating the initial `.pot` file

In the next step, `lektor-i18n` will create the `.pot` and `.po` files containing all the strings in the `"$LEKTOR_PROJECT_ROOT"/contents/` folder which match any of the fields marked as translatable. The `.po` files will end up in `"$LEKTOR_PROJECT_ROOT"/i18n/`, as discussed before. To do this, run:

```bash
cd "$LEKTOR_PROJECT_ROOT"
touch babel.cfg # Don't ask me why, it complains otherwise
lektor build
```

After this step, you will find a `.po` file for each language in `"$LEKTOR_PROJECT_ROOT"/i18n/`, and each of these files contains an individual msgid for all strings found in the `contents` folder. Strings which are longer than one paragraph are split up into individual msgids by `lektor-i18n`.

## Editing the generated `.po` files

This is a manual step! Look into `"$LEKTOR_PROJECT_ROOT"/i18n/` and edit all the translations.

## Building the resulting static website

The final step is to build the website. To do this, run

```bash
cd "$LEKTOR_PROJECT_ROOT"
lektor build --output-path build
```

This populates the `"$LEKTOR_PROJECT_ROOT"/build/` directory with all the final, translated `.html` files. It can be hosted by any moderately decent HTTP(s) server.

# Next steps

We will now need to create a complete template, model, and content definition for the freedict website from scratch. Please discuss; some planning will be necessary for this, and it will take some time. I will update this section in time with a link to the repository, branch, or fork once we have agreed on something.