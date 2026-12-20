# sheetsee-tables - step-by-step manual

Every step below was run on 2026-12-20 on macOS (node v26.12.1) and the table was checked in
a real browser: rows render, headers sort, the filter narrows the rows, pagination pages and
the Clear button restores the full data.

## 0. Install

```bash
git clone https://github.com/jlord/sheetsee-tables.git
cd sheetsee-tables
npm install
npm run bfy        # builds test/sheetsee.js from index.js with browserify
```

`npm test` also runs `open test/index.html`; on a headless machine use `npm run bfy` instead and
open the page yourself.

## 1. Your data

An array of objects, one per row - exactly what Tabletop.js returns from a spreadsheet:

```javascript
var data = [
  { Animal: 'Cat', Name: 'Liza', Rating: 10 },
  { Animal: 'Dog', Name: 'Boo', Rating: 9 }
]
```

Spreadsheet column names become the object keys. Do not use spaces in them.

## 2. The HTML placeholder

```html
<div id="fullTable"></div>
```

## 3. The Mustache template

```html
<script id="fullTable_template" type="text/html">
  <table>
    <tr>
      <th class="tHeader">Animal</th>
      <th class="tHeader">Name</th>
      <th class="tHeader">Rating</th>
    </tr>
    {{#rows}}
      <tr><td>{{Animal}}</td><td>{{Name}}</td><td>{{Rating}}</td></tr>
    {{/rows}}
  </table>
</script>
```

- The template id must be the placeholder id plus `_template` (`fullTable_template`), unless
  you pass `templateID` yourself.
- `class="tHeader"` on a header makes it sortable. Its text must match the spreadsheet column
  name apart from spaces ("Place Name" is fine for `PlaceName`; "PLACENAME" is not).

## 4. Build the table

```html
<script src="sheetsee.js"></script>
<script>
  document.addEventListener('DOMContentLoaded', function () {
    var tableOptions = {
      data: data,
      pagination: 10,                 // omit to show every row at once
      tableDiv: '#fullTable',
      templateID: 'fullTable_template'
    }
    Sheetsee.makeTable(tableOptions)
  })
</script>
```

## 5. Add the search box (optional)

```html
<input id="fullTableFilter" type="text" placeholder="filter by..">
<a href="#" class="clear">Clear</a>
```

```javascript
tableOptions.filterDiv = '#fullTableFilter'
Sheetsee.initiateTableFilter(tableOptions)
```

The Clear control is matched by the `clear` class - `class=".clear"` is a common mistake and
does nothing.

## 6. Pagination

With `pagination: N` a block is appended to the table div:

```html
<div id="Pagination" class="table-pagination">
  Showing page 1 of 3
  <a class="pagination-pre">Previous</a><a class="pagination-next">Next</a>
</div>
```

Style `#Pagination`, `.pagination-pre`, `.pagination-next` and `.no-pag` (the disabled state)
in your CSS.

## 7. Common errors

| Symptom | Cause |
|---|---|
| Table stays empty | template id is not `<tableDiv id>_template` and no `templateID` was passed |
| No sorting | headers lack `class="tHeader"`, or their text does not match the column name |
| Clear does nothing | `class=".clear"` instead of `class="clear"` |
| Filter input ignored | `filterDiv` was not set before `initiateTableFilter` |

## 8. Verify locally

```bash
npm run bfy
# serve the repo and open test/index.html, or open the file directly
```

The test page shows a paginated, sortable, filterable table - the quickest proof that your
setup matches a working one.
