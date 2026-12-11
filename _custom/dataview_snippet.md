Dataview snippet to find grey PDF annotations in all zotero-items

```dataviewjs
// Zotero grey = #aaaaaa (also accepts #aaa)
// Zotero green = #5fb236
const GREY   = /<mark style="background-color:\s*#(aaa|aaaaaa)\b[^"]*">/i;
const GREEN = /<mark style="background-color:\s*#5fb236\b[^"]*">/i;

const COLOUR_TO_EXTRACT = GREY;

// Lines that start the next annotation or section
const HEADER = /^(<mark\b|Note$|#{1,6} |%% end annotations %%)/;
// Skip highlights whose marked PDF text is longer than this (comments not counted)
const MAX_CHARS = 300;

for (const page of dv.pages("#zotero-item").sort(p => p.file.name)) {
  const text  = await dv.io.load(page.file.path);
  const start = text.indexOf("%% begin annotations %%");
  const end   = text.indexOf("%% end annotations %%");
  const body  = start >= 0 ? text.slice(start, end >= 0 ? end : undefined) : text;
  const lines = body.split("\n");

  const hits = [];
  for (let i = 0; i < lines.length; i++) {
    if (!COLOUR_TO_EXTRACT.test(lines[i])) continue;
    // The marked text is the first paragraph after the header (up to the
    // first blank line); comment, image and page link follow after it.
    const chunk = [];
    let marked = "";
    let inMarked = true;
    for (let j = i + 1; j < lines.length && !HEADER.test(lines[j].trim()); j++) {
      const line = lines[j].replace(/^>\s?/, "");
      if (!line.trim()) {
        if (chunk.length) inMarked = false;
        continue;
      }
      if (inMarked) marked += (marked ? " " : "") + line.trim();
      chunk.push(line);
    }
    if (marked.length > MAX_CHARS) continue;
    hits.push(chunk);
  }
  if (!hits.length) continue;

  dv.header(3, page.file.link);
  dv.paragraph(hits.map(h => h.map(l => "> " + l).join("\n>\n")).join("\n\n"));
}
```