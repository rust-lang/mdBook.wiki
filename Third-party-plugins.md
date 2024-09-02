mdBook can be extended with external commands.
See the [mdBook Guide](https://rust-lang.github.io/mdBook/for_developers/index.html) for more information about extending mdBook.
The following is a list of community-developed plugins for extending mdBook.
If you are an author of a plugin, feel free to add it to this list!

## Preprocessors

- [`mdbook-journal`](https://benfalk.github.io/mdbook-journal/):  Workflow tool that can generate templated documentation, notes, measurements... 
- [`mdbook-blocks`](https://github.com/SlipperyBrick/Blocks): Add beautiful Bootstrap components to your books, also supports a live viewer for vscode to write and preview your books contents in real-time!
- [`mdbook-katex`](https://github.com/lzanini/mdbook-katex): A preprocessor rendering LaTex equations to HTML.
- [`mdbook-classy`](https://github.com/Reviewable/mdbook-classy): Adds support for kramdown-style CSS class annotations to paragraphs.
- [`mdbook-plantuml`](https://github.com/sytsereitsma/mdbook-plantuml): Renders [PlantUML](https://plantuml.com/) code blocks as images in your book.
- [`mdbook-toc`](https://github.com/badboy/mdbook-toc): Adds inline Table of Contents.
- [`mdbook-pagetoc`](https://github.com/slowsage/mdbook-pagetoc): Adds sidebar table of contents. Rust wrapper for [`mdBook-pagetoc`](https://github.com/JorelAli/mdBook-pagetoc).
- [`mdbook-svgbob`](https://github.com/fzzr-/mdbook-svgbob): Turns ASCII diagrams into SVG.
- [`mdbook-mermaid`](https://github.com/badboy/mdbook-mermaid): Uses [mermaid.js](https://mermaid-js.github.io/mermaid/#/) to create diagrams from text.
- [`mdbook-admonish`](https://github.com/tommilligan/mdbook-admonish): Adds support for Material Design admonishments, based on the [mkdocs-material](https://squidfunk.github.io/mkdocs-material/reference/admonitions/) implementation.
- [`mdbook-morsels`](https://github.com/ang-zeyu/morsels): Alternative client-side search solution.
- [`mdbook-graphviz`](https://github.com/dylanowen/mdbook-graphviz): Renders graphs using Graphviz
- [`mdbook-tera`](https://github.com/avitex/mdbook-tera): A Tera preprocessor that allows template-based rendering
- [`mdbook-template`](https://github.com/sgoudham/mdbook-template): A preprocessor that allows the re-usability of template files with dynamic arguments.
- [`mdbook-footnote`](https://github.com/daviddrysdale/mdbook-footnote): Adds support for auto-numbered footnotes.
- [`mdbook-indexing`](https://github.com/daviddrysdale/mdbook-indexing): Adds support for index generation.
- [`mdbook-cmdrun`](https://github.com/FauconFan/mdbook-cmdrun): A preprocessor that runs arbitrary commands and replace the stdout of these commands inside the markdown file.  
- [`mdbook-haskell`](https://github.com/j-rockel/mdbook-haskell): Source code includes for Haskell.
- [`mdbook-i18n`](https://github.com/funkill/mdbook-i18n): Enhance multi-lang version.
- [`mdbook-i18n-helpers`](https://github.com/google/mdbook-i18n-helpers): Translation support using a Gettext-based workflow.
- [`mdbook-keeper`](https://github.com/tfpk/mdbook-keeper): Better testing support for mdbook -- add third party crates and do testing during build.
- [`mdbook-yml-header`](https://github.com/dvogt23/mdbook-yml-header): Clean up the yml-header in top of files from ie. [obsidian](https://obsidian.md/)
- [`mdbook-private`](https://github.com/RealAtix/mdbook-private): A preprocessor that allows for private sections to be defined and hidden or kept.
- [`mdbook-hide`](https://github.com/ankitrgadiya/mdbook-hide/): A preprocessor for mdbook that adds support for hidden chapters.
- [`mdbook-yapp`](https://github.com/wisbery/yapp): A preprocessor for mdbook that simply replaces text in chapters.
- [`mdbook-inline-highlighting`](https://github.com/phoenixr-codes/mdbook-inline-highlighting): mdBook preprocessor that enables support for inline highlighting.
- [`mdbook-webinclude`](https://github.com/phoenixr-codes/mdbook-webinclude): A preprocessor that includes content over HTTP
- [`mdbook-numeq`](https://github.com/yannickseurin/mdbook-numeq): A preprocessor to automatically number centered equations and later create a link to these equations for a "LaTeX" type experience.
- [`mdbook-numthm`](https://github.com/yannickseurin/mdbook-numthm): A preprocessor to automatically number theorems, lemmas, etc.
- [`mdbook-mathpunc`](https://github.com/yannickseurin/mdbook-mathpunc): A preprocessor that prevents line breaks between inline math blocks and punctuation marks when using mdbook-katex.
- [`mdbook-embedify`](https://github.com/MR-Addict/mdbook-embedify): A preprocessor that allows you to embed apps to your book, like youtube, codepen and some other apps.
- [`mdbook-alerts`](https://github.com/lambdalisue/rs-mdbook-alerts): A preprocessor that add [GitHub Flavored Markdown's Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) (similar to [Obsidian's Callouts](https://help.obsidian.md/Editing+and+formatting/Callouts)) syntax support
- [`mdbook-repl`](https://github.com/MR-Addict/mdbook-repl): A preprocessor that allows you to execute code in your markdown book without any server. Python, Typescript, Javascript etc.
- [`mdbook-image-size`](https://github.com/lhybdv/mdbook-image-size): A preprocessor that supports image size syntax.
- [`mdbook-shiftinclude`](https://github.com/daviddrysdale/mdbook-shiftinclude): A preprocessor that allows included files to be shifted left or right.
- [`mdbook-codeblocks`](https://github.com/Roms1383/mdbook-codeblocks): A preprocessor to prepend customizable vignette to code blocks.
- [`mdbook-force-relative-links`](https://github.com/poliorcetics/mdbook-force-relative-links): A preprocessor to transform absolute links into relative ones 

## Backends

* [`mdbook-pdf`](https://github.com/HollowMan6/mdbook-pdf): Generate PDF, based on [headless_chrome](https://github.com/atroche/rust-headless-chrome) and [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/tot/Page/#method-printToPDF).
* [`mdbook-linkcheck`](https://github.com/Michael-F-Bryan/mdbook-linkcheck): Checks for broken links.
* [`mdbook-epub`](https://github.com/Michael-F-Bryan/mdbook-epub): An experimental EPUB generator.
* [`mdbook-man`](https://github.com/vv9k/mdbook-man): Generates man pages.
* [`mdbook-test`](https://github.com/Michael-F-Bryan/mdbook-test): A program to run the book's contents through [rust-skeptic](https://github.com/budziq/rust-skeptic) to verify everything compiles and runs correctly (similar to `rustdoc --test`)
* [`mdbook-i18n-helpers`](https://github.com/google/mdbook-i18n-helpers): Extract translatable text to a Gettext `.po` file.
* [`mdbook-asciidoc`](https://github.com/daviddrysdale/mdbook-asciidoc): Experimental [AsciiDoc](https://docs.asciidoctor.org/asciidoc/latest/) generator.
* [`mdbook-pandoc`](https://github.com/max-heller/mdbook-pandoc): Generate PDFs and more with [Pandoc](https://pandoc.org/).
* [`mdbook-typst`](https://github.com/LegNeato/mdbook-typst): Generate PDFs, PNGs, SVGs, and raw [Typst](https://github.com/typst/typst) markup.


## Other

* [`mdBook-pagetoc`](https://github.com/JorelAli/mdBook-pagetoc): Adds sidebar table of contents.
* [`mdbook-whichlang`](https://github.com/phoenixr-codes/mdbook-whichlang/tree/master): Powerful Code Blocks for mdBook