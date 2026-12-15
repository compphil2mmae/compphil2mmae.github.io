# Dokumentation zur Website

## Struktur

Das Repo `compphil2maae.github.io` ist öffentlich und enthält im branch `main` lediglich den Quellcode der Website. 

Über einen github-internen workflow in `.github/workflows/publish.yml` wird bei jedem push ins remote über hugo ein statische gitpages-html-Seite erzeugt. Der html-Output der `/public` und `/resources` directories wird ignoriert, ebenso die von hugo generierte `assets/jsconfig.json` (Build-Artefakt mit maschinenspezifischen Modul-Pfaden). Die Website ist unter https://compphil2mmae.github.io/ erreichbar.

Unter `/data/links.yml` liegt eine Sammlung an Links, die mit `{{< link "link-id" >}}Optionaler Text{{< /link >}}` referenziert werden können. Gedacht ist das insbesondere für Verweise auf Ilias Kurse o. Ä. die sich regelmäßig ändern, um diese nur an einer einzigen Stelle anpassen zu müssen und nichts zu übersehen.

## Vorgehen bei Änderungsvorschlägen

- Typos, kleine Bugs etc. können gern gleich direkt korrigiert werden.
- Bei größerer Eingriffstiefe sollten Änderungen zunächst in einem eigenen branch vorgenommen werden, den man vor Freigabe dann lokal testen und ggf. direkt in `main` mergen kann. 
- Größere Änderungen an Design oder Struktur, die vorheriger Diskussion und Abstimmung bedürfen, oder Probleme, die man nicht *ad hoc* umzusetzen weiß, können gern als issue gepostet werden.  
- Die Issue-List kann gern (mit entsprechenden Tags) auch als eine Art whishlist oder SOMEDAY/MAYBE-Liste dienen.

## Workflow für Implementierung von Änderungen:

1. Pull from `compphil2maae.github.io` 
2. Change website locally
3. check changes by running `hugo server --disableFastRender` or `hugo server --ignoreCache --disableFastRender` (falls Probleme auftauchen)
5. Commit locally
6. Push commit to remote repository `compphil2maae.github.io`
7. wait a couple of minutes & check auto deployment by visiting https://compphil2mmae.github.io/actions

## Hugo-Version (mise-Pin)

**Das Problem (Dez. 2026):** Nach einem Hugo-Update auf dem Laptop (≥ v0.170) schlug `hugo server` fehl:
- Hugo v0.170 hat die *extended*-Edition mit eingebettetem LibSass entfernt; Sass wird nur noch über externes Dart Sass kompiliert → Fehler `TOCSS-DART: ... Dart Sass not found` (und als Folge davon `nil pointer evaluating resource.Resource.RelPermalink`).
- Seit Hugo v0.156 sind `cascade._target` (in `config/_default/hugo.yaml`) und `.Site.Data` (in den Templates des Themes *blox-bootstrap v5.9.7*) entfernt worden → `ERROR deprecated: ... and subsequently removed`.
- Die Website im Deployment war davon **nicht** betroffen, da der GitHub-Workflow in `.github/workflows/publish.yml` die Hugo-Version über `WC_HUGO_VERSION: '0.151.2'` festpinnt.

**Die Lösung:** Die Hugo-Version wird pro Projekt über [mise](https://mise.jdx.dev/) festgenagelt — festgehalten in der eingecheckten Datei `mise.toml` (Tool `hugo-extended@0.151.2`; die *extended*-Variante ist nötig, weil die Seite SCSS mit LibSass kompiliert).

Einrichtung nach dem Klonen bzw. auf einem neuen Rechner:

```fish
# mise installieren (einmalig): siehe https://mise.jdx.dev/getting-started.html
# in ~/.config/fish/config.fish (bzw. bash/zsh-Äquivalent):
mise activate fish | source
# im Repo:
mise install          # installiert hugo-extended 0.151.2
hugo version          # muss "v0.151.2-...+extended" zeigen
```

Innerhalb dieses Repos löst `hugo` danach automatisch auf die gepinnte Version auf (außerhalb weiterhin auf die systemweite).

**Wichtig:** Wenn die Hugo-Version je geändert wird, dann **beide** Stellen gemeinsam anpassen:
- `mise.toml` (lokale Entwicklung)
- `WC_HUGO_VERSION` in `.github/workflows/publish.yml` (Deployment)

Hinweis: Neuere Hugo-Versionen erfordern neben der Anpassung von `cascade._target` → `cascade.target`, `languageCode`/`languageName` → `locale`/`label` und `imaging.quality` → `imaging.jpeg.quality` etc. auch ein Theme-Update der Hugo-Blox-Module (v5.9.7 nutzt `.Site.Data`). Bis dahin einfach beim Pin bleiben.

## Editing
To create new content, the clean way ist to run `hugo new content/publication/<my-publication>` (e.g. for a publication, but also for event, post, etc.).  
Since bundled (multiple file) archetypes don't work with the content kind flag, there is a script for the research seminar to facilitate the process.  
Alternatively simply copy paste a similar existing file and adjust the front matter.

### Front matter
Ist das definieren vom Aufbau der Seite in Yaml parametern. Wichtigste Optionen sind in der Doku von [Hug Blox](https://docs.hugoblox.com/reference/front-matter/) festgehalten
- `image` Objekte können entweder:
  1. in zweisprachigen Versionen im selben Ordner als `featured.en.png/jpg` & `featured.de.png/jpg` abgelegt werden
  2. universalsprachig im selben Ordner als `featured.png/jpg` abgelegt werden
  3. zur Vermeidung von Redundanzen relativ aus den `/assets/media/` Dateien referenziert werden, z.B. `filename: Logos/isus/utilitarian-flag.png`
     - Soll das Bild aus dem Markdown selber (außerhalb des Front-Matter/---) referenziert werden kann es sein, dass der Pfad inclusive `/media/` angegeben werden muss
     - > aus irgendeinem Grund kann es zu Fehlern führen, wenn die Ordnerstruktur nicht lower-case a-z (ohne Sonderzeichen) ist! Datei selber kann anders benannt werden.
- `.pdf` Objekte können entweder:
  - universalsprachig im selben Ordner als `<ordnername>.pdf` abgelegt werden (priorisiert, wenn nur für einzelne Seite relevant)
  - im static bereich abgelegt werden und mit `url_pdf: <pdfpfad>.pdf` referenziert werden (relativ zum static folder, e.g. `url_pdf: /uploads/hinweise-essays.pdf`)
- `Text/String`
  - Multiline:
    - um in YAML Parametern (nicht im plain MD) multiline Text zu verwenden bzw einfach zu formatieren sollte der String Parameter mit `|` starten und der Inhalt in den folgenden Zeilen mit (zwei) Leerzeichen eingerückt werden.
    - E.g.:
      ```yaml
      abstract: |
        Dies ist ein Abstract Text.
        Er hat mehrere Zeilen.
      
        Jede weitere Formatierung ist normal wie in MD (Leerzeile für Absatz, zwei Leerzeichen am Ende der Zeile für eine neue Zeile).  
      ```
  - jede weitere Textformatierung folgt normalen MD Syntax, genauer ausgeführt z.B. [hier](https://www.markdownguide.org/extended-syntax/#task-lists)
  - es kann sein, dass im Seiten template kein "markdownify" aufgerufen wird, dann wird der Parameter als reiner String behandelt.
### Team
Besteht aus `Team`, `Associates` & `Alumnae & Alumni`.

#### Team
Alle mit einem KIT-Beschäftigungsverhältnis.

#### Associates
Ohne Beschäftigungsverhältnis, aber mit Betreuungsverhältnis (bei Prommotion) oder Lehrauftrag.

#### Alumnae & Alumni
Ehemalige Doktorand*innen oder Professor*innen

### Events
Sind unterteilt in `Workshops`, `Talks` und `Guest Lectures`.
- `Workshops`
  - sind nur Veranstaltungen, die von CompPHIL²MMAE (mit)veranstaltet werden.
  - Tag ist `Workshops` (DE & EN)
- `Talks`
  - sind Vorträge, die von CompPHIL²MMAE Angehörigen gehalten werden, aber im Rahmen einer anderen/externen Veranstaltung.
  - Tag ist `Vortrag` (DE) bzw. `Lecture` (EN)
- `Guest Lectures`
  - sind nur Vorträge Externer, die im Rahmen einer von CompPHIL²MMAE ausgerichteten Veranstaltung gehalten werden.
  - v.a. Forschungsseminar & Kolloquium
    - Achtung hier nicht alle Termine einstellen, nur die externen (die mit Ort in Klammern)
  - Tag ist `Gastvortrag` (DE) bzw. `Guest Lecture` (EN)

Für das Forschungsseminar existiert ein script, das mit ```python new_research-semiar yymmdd "<topic>" "lecturer"``` ein neues Event anlegt und die Frontmatter Parameter automatisch ausfüllt.
Nur Übersetzungen des Titels und ggf. von Städtenamen müssen wenn gewollt manuell vorgenommen werden.

### Publications
To help import (multiple) new publications, the [academic tool](https://github.com/BuildLore/academic-file-converter) can be used.
1. Install the tool: `pip install -U academic` (python3 is a prerequisite)
2. collect all publications to be imported (e.g. as export from zotero) in a BibTeX file (e.g. use the `content/pubs_to_import.bib` file).  
   - **Tipp:** the more information included here, the less manual work later.
   - Cheatsheet about BibTeX and comprehensive list of available fields can be found [here](https://tug.ctan.org/info/biblatex-cheatsheet/biblatex-cheatsheet.pdf) and explanation of single fields [here](https://www.bibtex.com/format/)
   - <details>
     <summary>recommended ordering</summary>
     
     1. Required Fields
        - `author` is a list of author names ("Surname, Firstname" connected by and)
        - `title` is the title of the publication
        - `subtitle` is the subtitle of the publication
        - `year` is the year of publication
        - `journal`/`booktitle` is the name of the journal or book
        - `editor` list of editors
        - `translator` list of translators if applicable
     2. Publication Details
        - `series` is the series of the publication
        - `volume` is the volume number
        - `number` is the issue number
        - `pages` is the page list or range, if part of sth.
        - `chapter` is the chapter number
        - `edition` is the edition (number) of the publication
        - `eventtitle` for conference papers
        - `date` is the date (yyyy-mm-dd) of publication
        - `type` specifies the type of the publication more detailed/descriptive that the BibTeX entry type
        - `pubstate` is the publication state (e.g., 'In press', 'Forthcoming', 'Submitted')
     3. Publisher Information
        - `publisher` is the publisher of the publication
        - `address`/`location` is the (full) address/location (if only city/place) of the publisher
        - `institution`/ `organization`/ `school` to store the institution of the publication/thesis
        - `howpublished` to store a notice for unusual publications
     4. Identifiers & Links
        - `doi` is the DOI of the publication, without https://doi.org/ (also in `cite.bib`)
        - `isbn` is the ISBN of the publication
        - `issn` is the ISSN of the publication
        - `url` is the URL of the publication
     5. Metadata
        - `abstract` if available
        - `keywords` is a list of keywords for the publication, represented as tags in MD files
        - `pagetotal` the number of pages the publication consists of (if standalone)
        - `language` the language of the publication (`german` or `english`)
     6. Miscellaneous
        - `note`(/`annote`) is a note/annotation for the publication

      </details>
3. run the tool: `academic import <path-to-bibtex-file> content/publication/`
4. transfer relevant parameter (e.g. volume, number, pages for articles) from the created `cite.bib` file to the `index.md` file, that are not automatically transferred by the import (Only the parameter specified [here](https://github.com/BuildLore/academic-file-converter/blob/main/academic/templates/publication.md) are automatically adopted - and also only if present)
   <details>
   <summary>auto transferred</summary>
   
   `title`, `authors`, `author_notes`, `date`, `publishDate`, `publication_types`, `publication`, `publication_short`, `doi`, `abstract`, `summary`, `tags`, `featured`, `url_pdf	url_code`, `url_dataset`, `url_poster`, `url_project`, `url_slides`, `url_source`, `url_video`, `image`, `projects`
   </details>
   
   **author needs to be corrected if has an own page** (from Prename Name --> prename.name)  
   publication needs to be shifted to journal, booktitle or publisher according to publication type. (and corresponding short form)
   
   optional additional parameters (need for manual transfer):
     - `publisher` (for book), `booktitle` (for chapter), `journal` (for article & review), if different from 'publication'
     - `school`/`institution` (for thesis/review)
     - `series`
     - `editor`
     - `pubstate`, if yet unpublished
     - `volume`, `number`, `pages` (for articles)
     - `address`/`location`
     - `isbn`, `issn` & `url`
     - `pagetotal`
     - `language`
     - `note`
5. *Optionally:*
   - add project affiliation
   - add content tag/kewords (also to `cite.bib`)
   - add abstract (also in `cite.bib`) - to get a new paragraph in rendered html two blank lines are needed, for just a linebreak <br> can be used
   - add PDF (add to publication sites folder, rename pdf to folder name or reference pdf with links, like described in [front matter](#front-matter))
   - add other links
     - DOI link is auto generated if correctly specified in original `cite.bib` or set as parameter `doi` in `index.md`
     - PDF & Cite links are auto generated if files correctly placed and named in publication sites folder (`<foldername>.pdf` and `cite.bib` - latter is he case when imported)
     - Convention so far - use [academicon](https://jpswalsh.github.io/academicons/) if available (e.g. `springer`, `philpaper`) and name for the Link as follows (with `ai` as icon_pack), for open access publications use `openaccess` as icon name + `URL` when referenced
     ```yaml
     links:
     # e.g. for Springer links
     - name: URL
       icon: springer
       icon_pack: ai
       url: https://link.springer.com/article/10.1007/s11229-023-04415-9
     ```
   - add image/thumbnail (see [front matter](#front-matter) `image`), use /assets/media/covers to store covers
   - add summary (preview in list views and links)
   - edit the sites content (e.g. add abstract, keypoints/insights, outcomes)
6. duplicate `index.md` file and adjust to german/english version so you get `index.en.md` and `index.de.md`, don't forget to translate or set translation into brackets.

#### AI instructions
- name the pdf (only if available) with "title-of-the-publication_author_year.pdf" (This way the displayed link is not auto generated and can be assigned with an icon)
- unnecessary/not fitting yaml attributes can be removed
- translate titles only from german to english and only additionally in brackets
### Shortcodes
Sind kleine html snippets die zur Wiederverwendung unter `/layouts/shortcodes/` definiert werden und einfach mit `{{< shortcode-id >}}` und ggf. parametern in den Markdown-Texten aufgerufen werden können.
Einige hilfreiche vordefinierte utilities sind in den [Hugo Docs](https://gohugo.io/content-management/shortcodes/) ausführlich beschrieben.  
Zusätzlich wurde ein shortcode `link` definiert, der auf die Links in `/data/links.yml` zugreift, um regelmäßig wechselnde Links (e.g. Ilias Kurse des aktuellen Semesters) zu verwalten & auf eimnal an allen vorkommenden Stellen ändern zu können.
