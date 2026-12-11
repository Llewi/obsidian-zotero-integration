Dataview snippet to find grey PDF annotations in all zotero-items

```dataviewjs
// Zotero grey = #aaaaaa (also accepts #aaa)
const GREY   = /<mark style="background-color:\s*#(aaa|aaaaaa)\b[^"]*">/i;
// Lines that start the next annotation or section
const HEADER = /^(<mark\b|Note$|#{1,6} |%% end annotations %%)/;

for (const page of dv.pages("#zotero-item").sort(p => p.file.name)) {
  const text  = await dv.io.load(page.file.path);
  const start = text.indexOf("%% begin annotations %%");
  const end   = text.indexOf("%% end annotations %%");
  const body  = start >= 0 ? text.slice(start, end >= 0 ? end : undefined) : text;
  const lines = body.split("\n");

  const hits = [];
  for (let i = 0; i < lines.length; i++) {
    if (!GREY.test(lines[i])) continue;
    const chunk = [];
    for (let j = i + 1; j < lines.length && !HEADER.test(lines[j].trim()); j++) {
      if (lines[j].trim()) chunk.push(lines[j].replace(/^>\s?/, ""));
    }
    hits.push(chunk);
  }
  if (!hits.length) continue;

  dv.header(3, page.file.link);
  dv.paragraph(hits.map(h => h.map(l => "> " + l).join("\n>\n")).join("\n\n"));
}
```