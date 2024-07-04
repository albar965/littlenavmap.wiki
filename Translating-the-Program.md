**First of all: Thank your for your interest in contributing to _Little Navmap_!**
## Translating the Program

**Keep in mind that the number of texts in such a program like _Little Navmap_ is huge and won't be translated in a few days or a week.
Also be sure to have a good knowledge of your native language as well as English. The translation tools listed below can help but you have to be able to review the results. You also need to have sufficient knowledge of aviation terms, whether from being a real pilot or a long-time simulator pilot.**

### Tools Installation

You have to install the Qt development environment since the translator tools are not available standalone.
But there is no need to compile the application.

**Note that you do not have to buy Qt.**

The installer and puts everything into `$HOME/Qt` or `C:\Qt`. No need to
run it with `su` or `sudo` on Linux. It will not change anything in the system.

#### Qt installation options for translators

Note that the used Qt versions differs from the one shown in the picture. Currently 5.15.2 is used. Any 5.15 version should do. Do not use Qt 6.

**Note that the development environment is free for open source software as _Little Navmap_ and its contributors. You do not have to pay at all. You might need to create an account if using the online installer. See links below.**

**Login and/or create a free account.**

![image](https://user-images.githubusercontent.com/15254956/209843713-f040b4a4-2c29-4512-b05f-afadefb90c74.png)

**Tools and software to install. Minimal installation options for Windows.**

![image](https://user-images.githubusercontent.com/15254956/209844512-6df7b7d1-d661-4f8e-92f5-b9996f95ea32.png)

**Download link for online installer:**
[Qt Downloads - Online Installers](https://download.qt.io/archive/online_installers/)

The translation tools are unfortunately not available standalone. You have to install the whole development package.

The Qt installation contains the translator tool _Qt Linguist_ and a few other command line tools. 
Note that there is no need to create an account during installation. Skip this part.

You can download the _Little Navmap_ sources for the latest version. It is not needed but helps
translating by showing the windows and dialogs in _Qt Linguist_.

Little Navmap Sources for the current/next release 3.0: 

  * https://github.com/albar965/littlenavmap/tree/release/3.0 
  * https://github.com/albar965/littlenavconnect/tree/release/3.0
  * https://github.com/albar965/atools/tree/release/4.0

Click the green button on the top right and select `Download`.

### Getting the Translation Files

There are three projects which contain translatable texts: 

* `littlenavmap` The main program.
* `littlenavconnect` The networking program.
* `atools` A library that is used by the two above.

Each project contains `.ts` source files e.g. `littlenavmap_XX.ts` for translatable texts which are the files to be edited.
The files `littlenavmap_XX.qm` are compiled binary files which cannot be edited.

#### Option 1: Translation Files sent by EMail

Ask me and I'll send you the files for your language. Copy `atools_XX.ts`, `littlenavconnect_XX.ts` and `littlenavmap_XX.ts` into the base directory of the extracted sources (besides `littlenavmap.pro` and `littlenavconnect.pro`).
Once done send the files back to me.

#### Option 2: Translation Files extracted from Sources (preferred method)

Clone the three repositories `atools`, `littlenavconnect` and `littlenavmap`.

Alternatively, if you do not want to use Git you can also download the sources from the release pages at Github.
Release pages are here: [atools](https://github.com/albar965/atools/releases), [Little Navconnect](https://github.com/albar965/littlenavconnect/releases) and [Little Navmap](https://github.com/albar965/littlenavmap/releases).

Add you language to the project file to the `TRANSLATIONS` variable.
Run `lupdate` to create the `*.ts` files.
Once done create a pull request on Github. See [here](https://github.com/albar965/littlenavmap/wiki/PullRequest) for information on pull requests.

### Translation Process

[Overview of the Translation Process](http://doc.qt.io/qt-5/linguist-overview.html).

Read this if you'd like to get and update the translation files yourself:\
[Release Manager](https://doc.qt.io/qt-5/linguist-manager.html)

The `*.ts` are the files where the translations
will be stored. These are text files and can be saved as a
`*.qm` by Qt Linguist using the `File` -> `Release` function.

Open the files with _Qt Linguist_ (`C:\Qt\5.15.2\mingw73_32\bin\linguist.exe` or a similar path).
On Linux the command line tools can be found in `$HOME/Qt/5.15.2/gcc_64/bin`

[Qt Linguist manual for translators](http://doc.qt.io/qt-5/linguist-translators.html). 
**Read this if you are not familiar with _Qt Linguist_.** The linguist uses a quite intelligent and time saving workflow. It is really build to translate thousands of phrases and has a lot of checks and validation logic in it.

Once done I can add it to the next release or 
build a download package from it which I can put on my webpage and you can also put it on yours.

Users can just add the package to the program directory and the program will show up in their language.

If you check out my sources you can load the project into _Qt Creator_.
The linguist then even shows the dialogs and windows graphically. No
compiling needed and much easier to orientate.

### Testing

You need a compiled/binary version of the program which can be a release, beta or development version. These can be either publicly available version or one I send you by mail.

Create the `*.qm` files with Qt Linguist using: Main menu -> `File` -> `Release`

Copy the `atools.qm` and the corresponding 
`*.qm` for the program (_Little Navconnect_ or _Little Navmap_) into the sub-directory `translations` besides the executable. 

You can force the GUI language of _Little Navmap_ by adding `Language=XX` to the `[Options]` section in the `C:\Users\YOURUSERNAME\AppData\Roaming\ABarthel\little_navmap.ini` or `$HOME/.config/ABarthel/little_navmap.ini` file. `XX` is a two letter language code like `en`, `de` or `fr`.

### Updating on new Program Versions

Texts will changed or be added during continued development of the program and when new versions arrive. If a translation is not available the program will show the English text or phrase during runtime.

Therefore it is needed to update the translations from time to time.

#### Option 1: Per e-mail

I run the `lupdate` tool on the translation files and send you the updates which will contain a few new untranslated texts. Translate, test, send back and we are done.

#### Option 1: Per Git

1. Update the cloned Git repositories and switch to the right branch like `release/1.8` that directs to betas and releases.
2. Run `lupdate *.pro` in each program directory to extract new texts from the sources.
3. Translate.
4. Test using.
5. Create a pull request on Github and I'll merge your changes back.

## About Phrases and Text

Each button or menu text should have an accelerator or a mnemonic indicated by a `&` in the text. These are the underlined characters in the GUI. In Windows you have to press Alt to see them. They allow to access functions with the keyboard. I.e. `Alt+F` goes opens the file menu. Then press `o` to open a flight plan.
When you find an `&` you can assign it as it fits best into your language. It is nice if the letters are unique in a menu but not required.

`%1`, `%2`, etc. are placeholders for other information like VOR types, numbers etc. You can change the order of these symbols according to your language.
Do not translate placeholders like `%dist%`, %alt%` or similar since i use these to add units like _NM_ or _Meters_ into the text.

You will also find carriage returns in text which are shown as `¶` and have to be kept. Also there is HTML text where you translate only the phases inside the HTML.

If there is a space at the start or end of the text keep the space according to the source.

You will find very short text snippets like `, `. Keep these as they are. Most languages do not need to translate these.

**It is important that placeholders like `%1` are kept in the text. The order is not important.**

**Phrases referring to menu items or buttons in the program are typically enclosed in double quotes `"`. Keep the references
in sync with the actual buttons or menu items.**

## About Translating Texts

Do not try to be creative or funny. Check other applications or web pages in your language to find common aviation or domain specific translations. 

**Using texts from automatic translators always need to be reviewed. Never take a text as is.**

**Online translation programs:**

- [DeepL](https://www.deepl.com/translator)
- [LibreTranslate](https://libretranslate.com)
- [LanguageTool](https://languagetool.org/)

Check common and widely used applications like MS Word, LibreOffice or a web browser to find the translation of terms like "Save as" in your language. Do not try to invent new phrases but keep words consistent.

## Creating a Translation Package

A translation can be distributed as an add-on package if it was finished in the middle of a release cycle. 

To build a package download the template here: [littlenavmap_translation_XX.zip](https://albar965.github.io/downloads/littlenavmap_translation_XX.zip)

Extract the zip file.

Look for `TODO` marks in the English `README.txt` template and replace the text. The rest of the file is generic for all translations. No need to change.

Then copy the whole `README.txt` file and translate the content of the file and the filename to your language (e.g. from `README.txt` to `LIESMICH.txt` or `LEAME.txt`). 

Add the translation files and optional PDF help files to the directory structure of the extracted template. The `README.txt` contains the file structure as a hint. Only add the compiled `*.qm` files and *not* the sources (`*.ts`).

Create a zip file with the full structure, your added translation files, help files, the `README.txt` and your translated `README.txt` file. Replace the `XX` in the zip file name with your language code (e.g. `fr`, `de_AT` or `pt_BR`).

Send the file to me so I can publish it on my [home page](https://albar965.github.io/) and add it to the latest release on the [Github Release Page](https://github.com/albar965/littlenavmap/releases).

Feel free to publish the file on your own home page or send it to the local flight simulation sites in your home country.