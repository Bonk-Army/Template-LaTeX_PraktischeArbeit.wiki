# Abkürzungsverzeichnis

## Wo befinden sich die notwendigen Dateien?
Unter [directories/acronyms.tex](https://github.com/Bonk-Army/Template-LaTeX_PraktischeArbeit/blob/master/directories/acronyms.tex)
## Wie lege ich einen Eintrag an?
```
\acro{<abkürzung>}[<abkürzung>]{<abkürzung-ausgeschrieben>}
```	

# Glossar

## Wo befinden sich die notwendigen Dateien?
Unter [directories/glossary.tex](https://github.com/Bonk-Army/Template-LaTeX_PraktischeArbeit/blob/master/directories/glossary.tex)
## Wie lege ich ein Eintrag an?
```
\newglossaryentry{<gewünscher-named-im-system>}
{
	name={<begriff>},
	description={<definition>},
}
```
## Troubleshooting

_Mein Glossar erscheint nicht 🙃_

> In der [PaketeProjektarbeit.sty](https://github.com/Bonk-Army/Template-LaTeX_PraktischeArbeit/blob/master/config/PaketeProjektarbeit.sty) automake auf 'true' setzen