# Excel

## Quick Tips

* Run `excel /x` to open a new isolated Excel instance/process
* VBA to refresh just a range (not whole sheet): `ThisWorkbook.Sheets("KokoSheet").Range("A1:B2").Calculate`
* **Change default format/template**
  * In Excel, File > Options > *When creating new workbooks* (note: only for new workbooks created from within Excel itself)
  * In Windows, replace **EXCEL12.XLSX** template in *C:\Program Files\Microsoft Office\root\vfs\Windows\SHELLNEW* (make backup first)
* [excelisfun](https://www.youtube.com/@excelisfun)
* [Find external links](https://www.ablebits.com/office-addins-blog/find-break-external-links-excel)
* [Leila Gharani](https://www.youtube.com/@LeilaGharani) = Excel shortcut keys you SHOULD know! (2022.02.21, already absorbed)

## Glossary

* *#N/A* (Not Available) = means a value cannot be found (common in lookup formulas eg VLOOKUP/XLOOKUP/MATCH)
* *#VALUE!* = wrong type of data in formula (ie incompatible data types eg text instead of expected number)
* *.xll* = Excel Add-in implemented as a compiled Windows library (à la DLL) that extends Excel with custom functions/commands/integrations
* **Array** = block of values (ie cells group like a range or in-memory structure in VBA/Interop) handled as a single unit
* **Excel-DNA** = .NET framework to generate XLL files (alternatively: Microsoft's Excel SDK in C/C++, PyXLL a Python Excel add-in itself)
* **Macro** = perform action or automate tasks, can be run manually, from a button
* **Running Object Table** (ROT) = system-wide COM registry where running COM servers (like a live *Excel.exe*) can publish themselves so clients can attach to an already running instance instead of a fresh one
* **Spill** = when some values exceed their initial cell and overflow into adjacent ones
* **Single-Threaded Apartment** (STA) = thread used by UI (coming from COM threading) on which all interactions must execute
* **User-Defined Function** (UDF) = custom formula/function typically written in VBA (or C# via Excel-DNA) complementing built-in ones (eg SUM, VLOOKUP/XLOOKUP)
* **VLOOKUP** = find things in a table or a range by row
* **XLOOKUP** = improved VLOOKUP (any direction and returns exact matches by default, making it easier and more convenient to use)

## (Alt) Menus

* `A` = **Data**
  * `AT` = *Filter* (turn header into sort/filter cell)
  * `AG` = *Group* Columns/Rows
    * *Auto Outline* = let Excel determine formula-style columns/rows can be grouped
  * `AU` = *Ungroup*
* `D` = **Legacy**
  * `DFS` = *Clear Filter* (clears current selection for all filters)
* `E` = **Legacy**
  * `ES` = *Paste Special* (after copying some cells, or from outside Excel, same as `Ctrl + Alt + V`)
* `F` = **File**
  * `FT` = **Options**
    * *Advanced > Editing Options* > untick 'Use system separators' to fix regional settings for Decimal/Thousands separators
    * *Customize Ribbon > Customize the Ribbon* > tick 'Developer' checkbox in right Main Tabs list to add Developer tab (for Macros)
* `H` = **Home**
  * `HE` = (Editing >) *Clear*
    * `HEA` = *Clear All*
    * `HEF` = *Clear Formats*
  * `HK` = *Comma Style* (format as thousands separator, ideal for accounting large numbers)
  * `HL` = (Styles >) **Conditional Formatting**
    * `HLN` = *New Rule…* (> *Use a formula (…)* to color selected range depending on one column's cells value eg `=$C2="Value"`)
    * `HLR` = *Manage Rules…*
  * `HN` = (Number >) **Number Format**
    * `HNS` = *Short Date* (convert number to Short Date)
  * `HO` = (Cells >) **Format**
    * `HOA` = *AutoFit Row Height*
    * `HOH` = *Row Height…*
    * `HOI` = *AutoFit Column Width* (automatically adjust columns width to contained data, same as legacy `OCA`)
    * `HOR` = *Rename Sheet*
    * `HOW` = *Column Width…*
* `L` = **Developer** (after activating it in Options menu)
  * `LAS` = *Macro Security* (enable/disable macros, file extension must be `.xslm`)
* `M` = **Formulas**
  * `MH` = *Show Formulas* (toggle formulas display)
  * `MN` = *Name Manager* (add/delete/edit cell names)
  * `MMD` = *Define Name*
* `P` = **Page Layout**
  * `PRS` = *Set Print Area* (select cells to print exclusively, `PRC` to clear)
  * `PRC` = *Clear Print Area*
* `W` = **View**
  * `WVG` = *Gridlines* (toggle gridlines)

## Shortcuts

Note: shortcuts including numbers require holding `Shift` on EU keyboard as num pad does not work (except for `+` & `-`)

* Down/Up/Right/Left = `Enter`, `Shift + Enter`, `Tab`, `Shift + Tab`
* `'` = Format cell value as string
* `$` = coordinate *freeze* when copy-pasting cells
  * Eg *$A1* = freeze a column's reference (when copy-pasting a cell horizontally)
  * Eg *A$1* = freeze a row's reference (when copy-pasting a cell vertically)
  * `F4` (while in Edit mode) = cycle through column/row dollar freezing combinations in current formula
* `F2` = switch to Edit mode (alternatively, click Formula bar)
* `F5` = Go To (see `Ctrl + G`)
* `F9` = recalculates entire workbook
* `Alt` = display ribbon menu shortcut labels
* `Alt + =` = auto-sum adjacent cells (both horizontally & vertically, at the same time)
* `Alt + ;` = select only visible cells if row/columns where hidden (easy way to detect that)
* `Alt + Down` = display dropdown showing all previous string values in same column (ie quick enum-like value selection)
* `Alt + Enter` (in Edit mode) = add newline inside a cell
* `Alt + F1` = generate a bar chart using the selected data
* `Alt + F8` = Macro menu: *Run*, *Step into*, *Edit*, *Create*, *Delete*, *Options…*
* `Alt + F11` = open Microsoft Visual Basic for Applications (VBA) IDE
* `Ctrl + +` or `Ctrl + -` = insert or remove a row/column (select an existing row/column beforehand to skip dialog, also insert after cut/copying to clone/move)
* `Ctrl + '` or `Ctrl + "` or `Ctrl + D` = clone down above cell value
* `Ctrl + ;`/`Ctrl + :` = insert current date/time
* `Ctrl + Enter` (in Edit mode after selecting multiple cells) = paints active cell's content (ie value or formula) into other selected cells
* `Ctrl + Left/Right/Up/Down` = go to first/last cell horizontally/vertically (add `Shift` to select range)
* `Ctrl + Page Up/Down` = go to previous/next sheet
* `Ctrl + &` = surround with border
* `Ctrl + 1` = Format cells
* `Ctrl + 9` = hide current row(s)
* `Ctrl + 0` = hide current column(s)
* `Ctrl + E` = Flash Fill (ie fills data down a column based on detected pattern eg adjacent column substring)
* `Ctrl + F` = Search (search in *Values* to search displayed values, otherwise hidden by underlying formulas)
* `Ctrl + G` = Go To (cell or range), *Special…* allows quick selection of cells by blanks/formulas errors/etc
* `Ctrl + L` or `Ctrl + T` = create table (also in Home > Format as Table, works with a single cell selected)
  * All table references (Charts, formulas, pivot) are automatically updated as the table's data is changed
  * Strip table style/formatting = *Table Design > Table Styles > (dropdown) > Clear*
  * Remove table = *Table Design > Tools (group) > Convert to Range* (alternatively Data > *Filter*)
* `Ctrl + N` = create new book
* `Ctrl + R` = copy value of left cell
* `Ctrl + V, Ctrl, V` = copy values
* `Ctrl + Z` = cancels last auto-formatting upon pasting
* `Ctrl + Alt + {n}` = creates a header-level text in Microsoft Word
* `Ctrl + Shift + L` = toggle filter
* `Ctrl + Shift + V` = paste without formatting (works in many other Windows applications)
* `Ctrl + Space` = select whole column
* `Shift + Space` = select whole row
* `Shift + Alt + Left/Right` (or *Data > Outline > Group*) = Group/Ungroup
* `Shift + F9` = recalculates active sheet
* `Shift + F11` = insert new sheet
* `Right-Click` (on selected Column/Row) > Hide/Unhide
* `Drag Down` square at bottom-right dot of selection = fill handle (ie generates values continuing selected sequence/series, only in one dimension)
* `Drag a cell corder` = move selection (or insert if also holding `Shift`)
* `Scroll Lock` = switches to arrow keys scrolling screen (instead of moving between cells)

## API (Formulas)

* `COUNTA(range)` = counts non-empty cells
* `COUNTIF(range, pattern)` = counts only cells satisfying pattern (with wildcards)
* `INDIRECT(text)` = returns a reference (eg *C2*) given by text expression (eg `=INDIRECT("C" & ROW())`)
* `ROW()` = current row
* `SUMIF(range, criteria, [sum_range])` = adds only cells satisfying criteria (ie a string eg *">100*, with wildcards), from itself or another range
* `SUMIFS(sum_range, criteria_range1, criteria1, [criteria_range2, criteria2])` = adds cells based on multiple criteria of other columns (eg filter by rows & columns)
* `UNIQUE(range)` = distinct values
* **Curly Braces** = spilled array
  * `{a;b;c}` = will expand into a vertical array spilling down
  * `{a,b,c}` = will expand into horizontal array spilling right
  * Eg `=DATE(2025,{1;4;7;10})` will produce 4 quarterly cells
* **Range**
  * `{Cell}#` = indicates (growing) range of spilled array (eg `B2#` if *BE* is first cell of spilled array)
* **Square Brackets**
  * `Table[Column]` = table column range reference (or just clicking table column header)
  * `Table[@Column]` = table cell on same row reference (or within table itself just `[@Column]`)
* **Wildcards** = `*` (many characters), ´?´ (one character), `??` (two characters), etc
  * `~` = escape character for wildcards (eg `*~?*` for a literal *?* surrounded by stuff), including itself

## Extensions

* [Analysis ToolPak add-in](https://support.microsoft.com/en-us/office/use-the-analysis-toolpak-to-perform-complex-data-analysis-6c67ccf0-f4a9-487c-8dec-bdb5a2cefab6)
  * [Descriptibe Statistics](https://www.excel-easy.com/examples/descriptive-statistics.html)
