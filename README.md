# MDtoHTML

small homegrown organic HTML from markdown generator.

Plain Python, no dependencies. Markdown goes in, HTML comes out.

[little blog made with the static generator](https://alexpeirano.github.io/MDtoHTML/how-we-met/)

## How it works

The generator reads everything **relative to the folder you run it from**:

```
content/        your .md files (subfolders become subpages)
static/         css, images… copied as is
template.html   the page shell, with {{ Title }} and {{ Content }}
docs/           the output (emptied and rebuilt on every run)
```

So the generator can stay here and build any other folder.

## Tutorial

1. Make a folder for your site with this layout:

   ```sh
   mkdir -p mysite/content mysite/static mysite/docs
   cd mysite
   ```

2. Write a `template.html`:

   ```html
   <!doctype html>
   <html>
     <head>
       <meta charset="utf-8" />
       <title>{{ Title }}</title>
       <link href="/index.css" rel="stylesheet" />
     </head>
     <body>
       <article>{{ Content }}</article>
     </body>
   </html>
   ```

3. Write `content/index.md`. It needs a `# Title`, which becomes `{{ Title }}`.

4. Put your css in `static/index.css`.

5. Build it from inside `mysite`:

   ```sh
   python3 path/to/MDtoHTML/src/main.py "./"
   ```

6. Look at it:

   ```sh
   cd docs && python3 -m http.server 8888
   ```

   Then open http://localhost:8888.

## Base path

The argument rewrites every `href="/` and `src="/` in the pages:

- `"/"`: the default, for a site served at the root of a domain.
- `"/MDtoHTML/"`: for a GitHub Pages project site.
- `"./"`: lets you open a one-page site straight from the disk. Subpages would point to the wrong place.

## Markdown it understands

- `#` to `######` headings
- `**bold**`, `_italic_` and `` `code` ``
- `[links](url)` and `![images](url)`
- `>` quotes
- `-` lists and `1.` lists
- fenced ``` code blocks

Paragraphs are separated by a blank line.

## Tests

```sh
./test.sh
```
