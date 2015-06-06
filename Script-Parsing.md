## Script Parsing

#### Parsing Rules
* Filtration parses scripts from top to bottom, splitting the script into blocks each time it encounters the keyword `Show`, `Hide` or `# Section: `
* Any line starting with `#` before the first block is considered to be part of the script description (except the line directly above the first block if it is a comment, as that line is the description for the first block (see below)).
* The line directly preceding a `Show` or `Hide` block is considered to be the description of that block if it starts with `#`.
* Any comments on the same line as a filter item are ignored and stripped out.

#### Sections
Sections are a Filtration specific feature that represent breaks or bookmarks within a script. They are represented by a line starting with `# Section:` and cannot be longer than a single line. Any other comments in between Show and Hide blocks are ignored, which will result in loss of comments for existing scripts with section comments not created by Filtration.