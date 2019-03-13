> This project currently uses IronPDF, which only works for free during development. That means that it will not work unless you are using Visual Studio

# About this project
This is a simple C# program that downloads a wiki from GitHub, converts it to a merged Html and generates a PDF file with all the content of the wiki. I wrote it because I found no satisfactory way to create a single PDF in one step.

## Installation
No installation is required. Just download the last release from [here](https://github.com/borjafdezgauna/GitHubWikiToPDF/releases/latest).

## Usage
The program can be used in two different modes:

### Convert a Wiki hosted in GitHub to a PDF file
`GitHubWikiToPDF.exe -user=<github-user> -project=<github-project> -css=<css-file> -output-file=<output-file (.pdf)>`

Example: `GitHubWikiToPDF.exe -user=simionsoft -project=SimionZoo -output-file=SimionZoo.pdf -css=style.css`;
This downloads the wiki from https://github.com/simionsoft/SimionZoo and converts it to SimionZoo.pdf using style-sheet `style.css`

### Convert a locak markdown file to a PDF file
`GitHubWikiToPDF.exe -input-file=<input-file (.md)]> -css=<css-file> -output-file=<output-file (.pdf)>`

For example: `GitHubWikiToPDF.exe -input-file=mylocalfile.md -output-file=documentation.pdf -css=style.css`
This converts `mylocalfile.md` to ´documentation.pdf´ using style-sheet `style.css`

## Dependencies
When compiling, the only dependence is **IronPdf** which is downloaded automatically by Visual Studio using NuGet.

When running, the program requires **Git** to be installed, since it uses it to download the complete repository of the wiki.
