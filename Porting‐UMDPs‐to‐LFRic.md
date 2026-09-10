# Introduction

This page documents the steps to port the [Unified Model Documentation Papers (UMDPs)](https://upgraded-adventure-jznrmqp.pages.github.io/umdp.html), which describe the model-physics used in the UM, into the [lfric_apps documentation](https://metoffice.github.io/lfric_apps/science_guide/index.html).

The UM model-physics code was ported into LFRic some time ago, but initially the [UMDPs](https://upgraded-adventure-jznrmqp.pages.github.io/umdp.html) remained the only documentation of their science, numerical methods and implementation.  With various new developments now being implemented in LFRic's copy of the model-physics code but not the UM, the accompanying documentation needs to be similarly forked, so that it can be updated to consistently describe the LFRic model-physics independent from the UM!  In the [Spring 2026 release of lfric_apps](https://github.com/MetOffice/lfric_apps/releases/tag/vn3.1), a space for science documentation was created in the lfric_apps repository (see [#204: Add science guide section to documentation.](https://github.com/MetOffice/lfric_apps/pull/204)).  The onus is now on science code-owners and developers to port the documentation from the UMDPs into the lfric_apps science guide, and update it consistent with new developments in LFRic.

The UMDPs are still maintained consistent with the UM in the [um_doc](https://github.com/MetOffice/um_doc) repository (latest build: [umdp.html](https://upgraded-adventure-jznrmqp.pages.github.io/umdp.html)).  These are written in latex source and built as PDF files.  Meanwhile, the [lfric_apps documentation](https://github.com/MetOffice/lfric_apps/tree/main/documentation) (latest build: [lfric_apps/science_guide/index.html](https://metoffice.github.io/lfric_apps/science_guide/index.html)) is written in Sphinx / [ReStructuredText](https://restructuredtext-guide.readthedocs.io/en/latest/ch_syntax.html) (aka ReST, a markdown language used to build html for "read the docs" style web-pages).  Therefore, to port existing documentation from the UM to LFRic, a wholesale reformatting of the UMDP latex source into ReST is required.

# Suggested steps to port and reformat a latex UMDP to ReST in the lfric_apps science docs

1. Create a branch in the lfric_apps repository and `git switch` into it in your local clone of lfric_apps.

1. Find the science section where you want to add your new document.  This will be in your new lfric_apps branch, under:\
   `documentation/source/science_guide/<science_section_name>`\
   (where `<science_section_name>` will be one of `convection_schemes`, `turbulence_schemes`, `cloud_schemes`, etc).  NOTE: the first couple of science sections were added between vn3.1 and vn3.2; **you need to branch from *after* these were added to pick up some preparatory changes on the trunk**.  If the section you want to add a document under doesn't exist yet, create a new directory for it.  Then in that directory create a file called `index.rst`.  Populate this file with the section title and description (see the `index.rst` file in another existing section for an example / to copy the correct syntax).  Also copy the file `blank.svg` from another section into yours (used in figure formatting; see later). `cd` into the `documentation/source/science_guide/<science_section_name>` directory.

1. Copy the latex source for the UMDP you want to port from the [um_doc repository](https://github.com/MetOffice/um_doc) (including the required figures, include files, bibtex file) into the `<science_section_name>` directory in your branch.  Check any paths to included files specified in the latex source; change these if needed to point to the files you've copied into the current directory.

1. Change the name of the bibtex file to `refs.bib` (and change the reference to it in the .tex file consistently).

1. In the preamble section of the latex source file (before the `\begin{document}`), add this line:\
   ```\newcommand{\citeumdp}[1]{:umdp:`#1`}```\
   The UMDP latex source uses a custom macro `\citeumdp` to do inter-document citations.  But this macro isn't defined in the latex source (its in a UMDP-specific class or sty file).  We'll want to replace these `\citeumdp` instances with linked cross-references to the relevant other lfric_apps doc, but we can't do that until all the docs have been ported.  So for now we just want to insert placeholders so we can script the inter-doc cross-referencing later.  The pandoc utility (which we'll run below) unfortunately just deletes references to undefined custom macros.  So we need to ensure the `\citeumdp` macro is defined in the doc *before* running pandoc, or we'll lose the placeholders.

1. Convert the figures to `.svg` format, e.g. using inkscape:\
   `inkscape <filename>.eps --export-type=svg`\
   (you might also need --export-dpi=300 to improve quality, but this increases file-size).\
   To rotate images if needed, do:\
   `inkscape <filename>.svg --actions="select-all;transform-rotate:90;export-do"`\
   or\
   `inkscape <filename.svg> &` and edit interactively in the gui

   Failing that, you can also try the ImageMagick `convert` utility:\
   `convert -density 300 -background white -flatten <filename>.eps <filename>.svg`\
   (but I've had problems with this changing colour figures to black-and-white).

1. First pass at converting the main document source from `.tex` to `.rst` using the `pandoc` utility:\
   `module load pandoc/3.6.3`\
   `pandoc -s -f latex -t rst -o <filename>.rst <filename>.tex`\
   This will create the new document source-file in ReST format (we've set the name of the new `.rst` file the same as the existing `.tex` file, except for the file extension).  However `pandoc` is a somewhat blunt instrument and you'll initially find the cross-referencing, figures and bibliography are all broken, and many other formatting errors!  Don't delete the original `.tex` file yet (we'll need to extract a little more information from it to fix some formatting errors in the `.rst` file).
   Note we're loading the specific pandoc version 3.6.3 that the scripts below have been developed with.  A later pandoc version maybe available by default, but if it behaves differently the scripts may not work correctly.

1. We can now auto-fix many of the formatting problems in the `pandoc` output, using a stack of python scripts which I got copilot to create based on examples of the problems.  The AI-generated code used to do this is in a github repository here: https://github.com/MichaelWhitall/umdp_fixes.  To run this, first download a copy to a location of your choice:\
   `cd <script_dir>`\
   `curl -L https://github.com/MichaelWhitall/umdp_fixes/archive/refs/heads/main.zip -o repo.zip`\
   `unzip repo.zip`\
   The script files will then be in `<script_dir>/umdp_fixes-main`.\
   Now go back to your branch in your git clone of lfric_apps, to the directory containing your newly ported document:\
   `cd <my_clone>/documentation/source/science_guide/<science_section_name>`\
   and run all the python scripts you just downloaded via the provided bash shell wrapper script:\
   `<script_dir>/umdp_fixes-main/main.sh <filename>.rst`

   Or if you prefer, you can of course run the python scripts individually:\
   `module load scitools`\
   `python <script_dir>/umdp_fixes-main/<script_name>.py <filename>.rst`
   where `<script_name>` is one of the scripts listed below.
   You might want to do this in order to check the changes made by each script as you go, and commit each change in a small, traceable step (running all of them at once will likely make wholesale changes to the file; there are a huge number of problems to fix after just running pandoc!)

   If any of these scripts generate errors or warnings, or garble your document source in unexpected ways, *please report this to the script owner / maintainer (currently michael.whitall@metoffice.gov.uk).*

   Here are the available scripts and what they do:
   - **restore_eqnarray_labels**: Re-instate cross-referencing labels for latex math `align` regions (`pandoc` loses these for some reason).
   - **split_aligned_equations**: Split math `align` regions into separate rst math blocks if individual equations within the `align` need to be labeled and cross-referenced (ReST only allows labeling a whole math block, not individual lines within it).
   - **convert_tables**: Convert tables from "grid-table" syntax to "list-table".  `pandoc` automatically outputs all tables as "grid-table" (basically tables written using complicated "ASCII art"); these are inflexible / hard to work with (e.g. all wrapping of text within cells has to be done manually, and cross-referencing or math inside cells is a nightmare...)  Luckily ReST provides a much nicer "list-table" format for making tables (crucially lets you write source lines of any length in a cell and wraps the text within the cell automatically).
   - **fix_figures_from_latex**: Fix broken figures.  None of the figures display after running `pandoc`.  This is partly because it copies the image filenames from the latex source, but these need to be changed to point to the `.svg` files instead of the `.eps` files.  But `pandoc` also garbles the formatting and somehow loses all the figure captions (the script fetches these from the latex source and reinstates them in the rst file).  A note on how the script formats figures... `pandoc`'s `.. figure` blocks each point to a single graphics file, so by default they don't permit multi-panel figures (which are fairly ubiquitous in science docs!)  The workaround I've currently used is to make the main `.. figure` statement point to a blank graphics file (`blank.svg`), and then insert the actual figure graphics in a `list-table` contained in the figure legend.  Multi-panel figures can then be constructed by inserting each panel image in its own `list-table` cell.  The only visible symptom of this work-around is that the caption appears above the image instead of below (since ReST puts the "legend" underneath the "caption").
   - **fix_bibliography**: Reinstate the bibliography, and fix the formatting for all the citations.  `pandoc` doesn't seem to read the `.bib` file used by the latex source, so there is no references section and all citations are broken.  The script repairs all this by reading it from the `.bib` file.  NOTE: currently the name of the `.bib` file is hard-coded to be `refs.bib` in `umdp_corrections.sh`.  You'll need to either change the name of your bib file to that, or edit the script to read the right bib file.
   - **fix_eq_refs**, **fix_figure_refs**, **fix_table_refs**: Fix cross-referencing of equations, figures and tables (`pandoc` doesn't format these correctly; the in-line references to displayed equations don't work, and the refs to figures and tables have the numbers hardwired in the source so won't update if more are added).  The script restores latex-style numbering of equations and cross-referencing by number, like in latex.
   - **fix_section_refs**: Fix section cross-referencing (`pandoc` tries to retain section cross-referencing by number, except sections are no-longer numbered, and the now-useless numbers in the cross-references are just hard-wired in the text).  I failed to find a way to make ReST number sections automatically like latex does.  So instead, the script edits the cross-references to reference sections by title.  Its not as succinct, but at least it works!
   - **fix_umdp_refs**: Unfortunately pandoc even manages to mangle the placeholders we put in for inter-doc references (``` ` ``` characters get converted to apostrophes); correct for this.
   - **fix_dashes**: Remove spurious white-spaces after dashes which break ReST list blocks.
   - **fix_mathjax_compat**: Remove or convert certain latex math directives which don't render correctly in ReST.
   - **fix_subequations_blocks**: Change certain unsupported latex constructs for putting multiple equations in a block (e.g. "subequations") into "aligned" math blocks which are supported.
   - **fix_multiline_inline_math**: Fix in-line math regions split over multiple source lines, which pandoc breaks by getting the indentation of the continuation line wrong.
   - **fix_math_in_emphasis**: Fix in-line math nested inside bold or italic text (ReST doesn't support this and just renders the math syntax verbatim).
   - **fix_pandoc_footnotes**: Label and automatically number footnotes (pandoc gives them hardwired numbers, which will then break if a new footnote is added between 2 existing ones).
   - **reinstate_author_affiliations**: Some footnotes seem to disappear after running pandoc (namely those in the header section, often used to specify author affiliations); this script reinstates those from the latex source.
   - **remove_trailing_whitespace**: pandoc and some of the earlier scripts can leave stray spaces at the ends of some lines (and some of the UMDP latex source has these already!)  This script tidies them up.

   There are also some scripts to make a few changes just to make the `.rst` source comply with the [LFRic documentation style guide](https://metoffice.github.io/lfric_core/how_to_contribute/style_guides/documentation_style_guide.html):
   - **add_copyright**: Copyright notice added at start of file.
   - **fix_subsubsection_underlines**: Standardise format for section, subsection, subsubsection, paragraph headers.
   - **split_long_rst_lines**: Source lines longer than 80 characters are split-up.

   The bash wrapper script also includes the following command to convert non-ASCII characters to ASCII:\
      `iconv -f UTF-8 -t ASCII//TRANSLIT <filename>.rst > tmp.rst`\
      `mv tmp.rst <filename>.rst`\
   This removes a lot of unicode fancy apostrophes and quotation marks created by pandoc.  Annoyingly it also gets rid of accents or double-dots above letters, which are common in author names in the bibliography (these don't seem to be supported in ASCII?)

1. Try building the doc!  This is done by:\
   `cd <my_lfric_apps_clone_dir>/documentation`\
   `ml use ~lfricadmin/lmod`\
   `ml lfric`\
   `make clean html`\
   The built lfric_apps documentation can then be viewed:\
   `firefox build/html/index.html &`

1. In most cases, you'll likely need to manually fix a few other formatting issues that are one-offs or didn't lend themselves to automation via python scripts.  Check the output from the above make of the docs for errors or warnings (the make prints these directly to your terminal when you run it; it usually still succeeds even if there are errors, but parts of the doc may not display correctly).

1. If you want to share a link to the docs built from your branch (e.g. so people reviewing your change can see it), copy the built html into your public_html directory:\
   `mkdir ~/public_html/<my_branch_html>`\
   `cp -r <my_lfric_apps_clone_dir>/documentation/build/html/* ~/public_html/<my_branch_html>/.`\
   The built doc can then be viewed in a web-browser from windows at:\
   `https://wwwspice/~user.name/<my_branch_html>/science_guide/<science_section_name>/<filename>.html`

# Next Steps

Once you've followed all the above steps to take care of the change in format from latex to ReST, got the document to build, and checked that it all looks OK... Unfortunately there is still much work to do!  Many of the UMDPs are rife with UM-specific information that is not relevant or correct in LFRic (and some contain a lot of information that is out-of-date for the UM too).  At some point we need to read through our docs properly and tidy all this up.  While we are porting the docs, this is probably a good time to try and do this (though the initial porting and subsequent tidying-up don't all have to be done in a single Pull Request!)
