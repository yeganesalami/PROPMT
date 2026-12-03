Build me a private web app for reading and annotating research papers (PDFs), as a single-page artifact. Save all data to my account so it persists across devices.

LIBRARY
- Upload PDFs (drag & drop or file picker, several at once). Take the title from the PDF metadata if it looks valid, otherwise from the filename.
- Each paper has: editable title, paper date (guess it from the arXiv ID in the filename or the PDF metadata, mark guessed dates with "?", let me edit it as YYYY, YYYY-MM or YYYY-MM-DD), date added, reading status (To read / Reading / Done, switch to Reading automatically when I start scrolling), and tags.
- Folders: create, rename, delete (deleting a folder keeps its papers). Move papers by drag & drop onto a folder or with a folder menu. Show "All papers" and "Not in a folder" with counts.
- Sort papers by date added, newest first. Search across titles, tags, highlighted text and comments. Filter by status, folder and tag.
- A full-page library view (cards) when I click the app name, plus a library sidebar while reading.

READER
- Render PDFs with pdf.js with selectable text. Zoom (−, Fit, +), page counter "Page X / N" with type-to-jump, page numbers under each page.
- Open each paper in its own tab (like a browser), with × to close and middle-click to close. Remember open tabs and the scroll position per tab, and reopen the last paper near the last page.
- The toolbar above the paper can fold into one slim line (title, page counter, zoom).

HIGHLIGHTS & COMMENTS
- When I select text, show a small bar with 5 highlight colours (yellow, green, blue, red, purple, no category names), a "C" button and a "Comment" button.
- Highlights are semi-transparent (about 18% opacity) and stay correct at every zoom level.
- A notes sidebar on the right lists the highlights of the open paper in page order: page number, colour switcher, the quote, an auto-saving comment box, and Delete. Clicking a note scrolls to it in the paper; clicking a highlight in the paper opens its note.
- "C" (Clarity): send the selected passage plus surrounding page text and the paper title to Claude and show a card that explains it in 1–3 plain sentences, explaining jargon, without adding claims. Buttons: Stop, Copy, Save as note (saves the highlight with the explanation as a comment starting with "Clarity:").
- The Clarity card is draggable by its header and remembers where I moved it for the next explanations. Long explanations scroll inside the card, the card can be resized from its corner, and it always stays fully inside the window.

COMMENTS PAGE
- A top navigation bar with: Library (toggle sidebar / go back to the reader), Reader, Comments (with total count), Graph.
- The Comments page shows all highlights from all papers, grouped by paper as an accordion (closed by default, one open at a time, plus Expand all / Collapse all). Filter by colour, "With comments only", and search. Clicking a note opens the paper at that spot.

CITATION GRAPH
- A Graph page that shows which of my uploaded papers cite each other: scan each paper's text (especially the references section) for the exact titles or arXiv IDs of my other papers. Nodes coloured by reading status, arrows A → B meaning "A cites B", draggable nodes, "Only connected papers" filter. Clicking a paper lists what it cites and what cites it, with Open paper, × to remove a wrong link and a way to add a missing link by hand (shown dashed).

EXPORT
- Export a paper's notes as Markdown for Obsidian: YAML front matter (title, status, folder, paper_date, added, tags, source file, export date), then notes grouped by colour with the quote, page number and comment. Also "Copy" and "Export all papers".

LAYOUT
- Three columns: library sidebar | paper | notes sidebar. Both sidebars can be hidden and resized by dragging their edge (double-click to reset), remembered per browser. Hiding one must never move or hide the paper.
- Everything scrolls properly and is responsive: on phones show tabs (Library / Paper / Notes); the notes sidebar adapts when it is narrow.
- Calm, academic design: white paper on a soft grey desk, serif titles (Source Serif 4) and Inter for the interface, highlighter colours as the only accents, light and dark mode.

Before building, ask me any clarifying questions you need.
