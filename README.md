> [!WARNING]
> **Archived**: This repository is archived and no longer maintained.

<p align="center"><img src="docs/assets/banner.png" alt="tc-hashida-table: Shows Hashida-table key sequences for Japanese T-Code input in Emacs" width="880"></p>
<p align="center"><strong>Shows Hashida-table key sequences for Japanese T-Code input in Emacs</strong></p>
<p align="center"><a href="https://elispore.conao3.com/?q=repo:conao3/elisp-tc-hashida-table"><img src="https://img.shields.io/static/v1?label=elispore&message=elisp-tc-hashida-table&color=c96442" alt="Elispore"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/elisp-tc-hashida-table" alt="License"></a> <a href="https://github.com/conao3/elisp-tc-hashida-table/stargazers"><img src="https://img.shields.io/github/stars/conao3/elisp-tc-hashida-table?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#installation">Install</a> | <a href="#usage">Usage</a> | <a href="#license">License</a></p>
<h1>tc-hashida-table</h1>

An Emacs package for visualizing Hashida-table keyboard layouts for Japanese T-Code input.

## Overview

tc-hashida-table generates SVG diagrams that display the key sequences used in T-Code Japanese input. The Hashida-table is a visual reference showing which two-key combinations produce specific Hiragana characters.

## Features

- Generates clear SVG keyboard layout visualizations
- Displays Hiragana character mappings with their corresponding key sequences
- Uses filled and outlined circles to indicate first and second keystrokes
- Renders directly in Emacs buffers with SVG support

## Installation

Clone this repository and add it to your load path:

```elisp
(add-to-list 'load-path "/path/to/elisp-tc-hashida-table")
(require 'tc-hashida-table)
```

## Usage

To display the Hiragana reference table:

```
M-x tc-hashida-table-hiragana
```

<img src="images/hiragana.png" width="596" alt="The *hashida-table* buffer listing Hiragana characters with their keyboard diagrams">

Captured with `emacs -Q` and the `modus-operandi` theme.

This opens a buffer showing all basic Hiragana characters alongside their keyboard sequence visualizations. Each row displays:
- The Hiragana character
- SVG diagrams showing which keys to press (black circle = first key, outlined circle = second key)

## Requirements

- Emacs with SVG support (typically Emacs 25+)

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) for details.

## Author

Naoya Yamashita (conao3@gmail.com)
