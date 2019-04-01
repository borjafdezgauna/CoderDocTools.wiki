# About this project
This project features some tools I wrote to make documenting code a bit easier:

- AddLicense: prepends source code (C# and C++) with the licensing text read from a text file.
- Documenter: parses triple-slash comments from source code (C# and C++) and creates a markdown wiki with the documentation.
- MarkdownToPDF: converts a markdown wiki (either hosted in Github or from a local folder) to a single PDF file. I wrote it because none of the tools I found handled linked documents. Naturally, it works with wikis output by Documenter.

## Samples
### MarkdownToPDF
- simionsoft/SimionZoo

  `MarkdownToPDF project="SimionZoo" user="simionsoft" author="Simion Soft" output-file=SimionZoo.pdf` -> [PDF](https://mega.nz/#!PqoEFaoR!uuzuw4vwNfbs69XTLnYaI3BwIp5H7a6jWrNPWTTXwRM):

- picoe/eto

   `MarkdownToPDF project="Eto" user="picoe" author="Picoe Software Solutions" output-file=Eto.pdf` -> [PDF](https://mega.nz/#!yzwSkKQR!Ay5i5z6_MjoyXZeAEAGjABTnoiWTmZiHUvsPvxhp0bc)


## Installation
No installation is required. Just download the latest release from [here](https://github.com/borjafdezgauna/GitHubWikiToPDF/releases/latest).

## Usage

### MarkdownToPDF
#### Convert a Wiki hosted in GitHub to a PDF file
`MarkdownToPDF.exe -user=<github-user> -project=<github-project> -output-file=<output-file (.pdf)>`

Example: `MarkdownToPDF.exe -user=simionsoft -project=SimionZoo -output-file=SimionZoo.pdf -css=style.css`;
This downloads the wiki from https://github.com/simionsoft/SimionZoo and converts it to SimionZoo.pdf using style-sheet `style.css`

#### Convert a locak markdown file to a PDF file
`MarkdownToPDF.exe -input-file=<input-file (.md)]> -css=<css-file> -output-file=<output-file (.pdf)>`

For example: `MarkdownToPDF.exe -input-file=mylocalfile.md -output-file=documentation.pdf
This converts `mylocalfile.md` to ´documentation.pdf´

## Dependencies
When compiling, the only dependence is *PdfSharp* and *MigraDoc* which are downloaded automatically by Visual Studio using NuGet.

When running, the program requires *Git* to be installed, since it uses it to download the complete repository of the wiki.
