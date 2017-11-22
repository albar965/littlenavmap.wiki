# Translating

First of all: Thank your for your interest in contributing to _Little Navmap_!

## About translating the Manual

Get an account at https://www.gitbook.com and contact me so I can add you as a collaborator. Then checkout the book source using Git. Alternatively, I can send you the source Markup files of the book.

## About translating the Program

### Installation

You have to install the whole Qt development environment unfortunately
since the translator tools are not available standalone.

Note that you do not have to buy Qt. Neither did I and that is
perfectly ok if you develop open source software according to their license.

The installer is harmless and puts everything into `$HOME/Qt`. No need to
run it with `su` or `sudo` on Linux. It will not change anything in the system.
Have a look at the attached image for installation options.

**Download links:**

Windows: http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe

Linux 64 bit: http://download.qt.io/archive/qt/5.9/5.9.1/qt-opensource-linux-x64-5.9.1.run

Or, here for all versions: http://download.qt.io/archive/qt/

The Qt installation contains the translator tool Qt Linguist and a few other command line tools. 
Note that there is no need to create an account during installation. Just skip this part.

You can also download the Little Navmap sources for the latest version. It is not needed but helps
translating by showing the windows and dialogs in Qt Linguist.

Little Navmap Sources for the current/next release: 
  * https://github.com/albar965/littlenavmap/tree/release/1.8 
  * https://github.com/albar965/littlenavconnect/tree/release/1.8 
  * https://github.com/albar965/atools/tree/release/2.8 

Click the green button on the top right and select "download".

Copy the files `atools_XX.ts`, `littlenavconnect_XX.ts` and `littlenavmap_XX.ts` (I'll send you these by mail) into the base directory of the extracted sources (besides `littlenavmap.pro` and `littlenavconnect.pro`) and open it with Qt Linguist (`C:\Qt\5.9.1\mingw53_32\bin\linguist.exe`).
On Linux the command line tools can be found in `$HOME/Qt/5.9.1/gcc_64/bin`

### Translation Process

Qt Linguist manual for translators: http://doc.qt.io/qt-5/linguist-translators.html
Read this if you are not familiar with Qt Linguist. The linguist uses a quite intelligent and time saving workflow. It is really build to translate thousands of phrases and has a lot of checks and validation logic in it.

The `*.ts` are the files where the translations
will be stored. These are simple text files and can be saved as a
`*.qm` by Qt Linguist using the `Release Translations` function. You can get these from the Git repository or I can send them by email.

Once done you can send me all files back to me and I can add it to the next release or 
build a download package from it which I can put on my webpage and you can also put it on yours.

Users can just add the package to the program directory and it will show up in their language.

If you have not used the Qt Linguist before: You can mark your
translations as finished (`Ctrl+Return`). Result is a green checkmark. 
When I have a new version of my programs I'll merge the new texts into the `*.ts` files with
`lupdate`, send the files to you and then you only have to search for
unfinished translations.

If you check out my sources you can load the project into Qt Creator.
The linguist then even shows the dialogs and windows graphically. No
compiling needed and much easier to orientate.


## About Phrases and Text

Each button or menu text should have an accelerator or a mnemonic indicated by a `&` in the text. These are the underlined characters in the GUI. In Windows you have to press Alt to see them. They allows to access function with the keyboard. I.e. `Alt+F` goes opens the file menu. Then press `o` to open a flight plan.
When you find an `&` you can assign it as it fits best into your language. It is nice if the letters are unique in a menu but not required.

`%1`, `%2`, etc. are placeholders for other information like VOR types, numbers etc. You can change the order of these symbols according to the language.
Do not translate placeholders like `%dist%` or similar since i use these to add units like _nm_ or _meters_ into the text.

You will also find carriage returns in text which are shown as `¶` and have to be kept. Also there is HTML text where you translate only the phases inside the HTML.
