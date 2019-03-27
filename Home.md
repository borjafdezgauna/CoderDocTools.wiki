# About this project
This is a simple C# program that downloads a wiki from GitHub and converts it to a PDF file with all the content of the wiki. I wrote it because I found no satisfactory way to download/convert referenced pages and create a single PDF in one single step. This tool does.

## Samples
- [simionsoft/SimionZoo -> SimionZoo.pdf](https://mega.nz/#!GrwUwICI!kMO8tzDxQ78sqkzDleHOrBoe-J6yVXxgcMwMN8Tx0os)
- [picoe/eto -> Eto.pdf](https://mega.nz/#!Kqgi3KiB!fJvaXp_lVDMdnLmGtHlvWupt2UlK2j5Sz0KfkAfnQLE)

## Installation
No installation is required. Just download the last release from [here](https://github.com/borjafdezgauna/GitHubWikiToPDF/releases/latest).

## Usage
The program can be used in two different modes:

### Convert a Wiki hosted in GitHub to a PDF file
`MarkdownToPDF.exe -user=<github-user> -project=<github-project> -output-file=<output-file (.pdf)>`

Example: `MarkdownToPDF.exe -user=simionsoft -project=SimionZoo -output-file=SimionZoo.pdf -css=style.css`;
This downloads the wiki from https://github.com/simionsoft/SimionZoo and converts it to SimionZoo.pdf using style-sheet `style.css`

### Convert a locak markdown file to a PDF file
`MarkdownToPDF.exe -input-file=<input-file (.md)]> -css=<css-file> -output-file=<output-file (.pdf)>`

For example: `MarkdownToPDF.exe -input-file=mylocalfile.md -output-file=documentation.pdf
This converts `mylocalfile.md` to ´documentation.pdf´

## Dependencies
When compiling, the only dependence is *PdfSharp* and *MigraDoc* which are downloaded automatically by Visual Studio using NuGet.

When running, the program requires *Git* to be installed, since it uses it to download the complete repository of the wiki.
