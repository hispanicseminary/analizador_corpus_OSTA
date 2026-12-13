# Analizador Corpus OSTA
## Repository of tools used in the processing of the paleographical transcriptions
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18912253.svg)](https://doi.org/10.5281/zenodo.18912253)

### **Version 3.0** of the Analizador Corpus OSTA is available [here](https://github.com/hispanicseminary/analizador_corpus_OSTA/releases/tag/v3.0)

### Analizador Corpus OSTA (v3.0)
The Analizador Corpus OSTA is a textual analysis tool for processing the paleographic transcriptions used in the creation of the [Old Spanish Textual Archive](https://osta.oldspanishtextualarchive.org/).

It integrates the [FreeLing](https://nlp.lsi.upc.edu/freeling/node/1) libraries (Carreras, Chao et al. 2004; Padró 2011, 2012) and combines them with a series of routines so that, starting from the plain text of the paleographic transcriptions from the [Hispanic Seminary of Medieval Studies](https://hispanicseminary.org/) (HSMS), it is possible to obtain a text in XML format with all linguistic information incorporated, while also preserving all the structural characteristics of the work to facilitate its reading and subsequent presentation in search results.

Sánchez Marco (2010, 2011, 2012) carried out an initial adaptation of FreeLing to medieval Spanish, using part of the HSMS’s semi-paleographic transcriptions to build its golden corpus, train the program, and create and modify the resources and rules in the areas mentioned above. For our part, we have significantly improved and expanded FreeLing’s linguistic resources, particularly the dictionary—which now contains only medieval forms (more than 285,000)—and the affixation rules, whose section on clitic analysis has been expanded.

### Installation and running

1. Download the file corresponding to your operating system: Windows, MacOS, Linux
2. Extract the application to any folder
3. Download and install the most recent version of the dictionary
4. Click on `analizador-Corpus-OSTA`

### User Guide

The user guide is available [online](https://hispanicseminary.org/manuales/analizador/index.html).

### Development Team

- F. Javier Pueyo Mena (CSIC / Instituto Cervantes)
- Francisco Gago Jover (College of the Holy Cross / Hispanic Seminary of Medieval Studies)
- José Manuel Fradejas Rueda (University of Valladolid)

### Licenses

- The OSTA Corpus Analyzer is Copyright © 2026 by F Javier Pueyo Mena, Francisco Gago Jover, and José Manuel Fradejas Rueda. This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License or (at your option) any later version. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the [GNU Affero General Public License](http://www.gnu.org/licenses/agpl) for more details.
- [FreeLing](https://nlp.lsi.upc.edu/freeling/node/1) is licensed under the [GNU Affero General Public License](http://www.gnu.org/licenses/agpl). Under the GNU Affero GPL, you are free to use, modify, and distribute the software, provided that any derivative works or networked/web services utilizing FreeLing also make their source code available under the same license. Certain dictionaries, grammars, and external modules bundled with FreeLing originate from third-party projects and are subject to their own licenses (such as the Lesser General Public License for Linguistic Resources (LGPLLR)). You can check the COPYING file and the LICENSES folder in the [FreeLing GitHub repository](https://github.com/TALP-UPC/FreeLing) for module-specific terms.
- [Perl5](https://dev.perl.org) is Copyright © 1993 and later, by Larry Wall and others. It is free software; you can redistribute it and/or modify it under the terms of either: a) the [GNU General Public License](https://dev.perl.org/licenses/gpl1.html) as published by the [Free Software Foundation](http://www.fsf.org/); either [version 1](https://dev.perl.org/licenses/gpl1.html), or (at your option) any [later version](http://www.fsf.org/licenses/licenses.html#GNUGPL), or b) the "[Artistic License](https://dev.perl.org/licenses/artistic.html)".
- [Node.js](https://nodejs.org/en): is released under the [MIT license](https://opensource.org/license/mit), and bundles other liberally licensed OSS components. [Download](https://raw.github.com/joyent/node/v0.9.8/LICENSE) the license.
