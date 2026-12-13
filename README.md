# journal-2027-graph

A small starter graph for a 2027 journal. Plain Markdown files, MIT licensed. Made for Logseq (the file-based version, sometimes called OG) and readable in Obsidian or any text editor.

## What's in it

- `logseq/config.edn`: a minimal config. New journal pages get the Daily template, dates are `yyyy-MM-dd`, and the journals page shows your open tasks from the last two weeks.
- `pages/Templates.md`: three templates. Daily (tasks, a habits block, notes, one line about the day), Weekly review and Year review.
- `pages/Habits.md`: queries that read the habit properties from your daily pages (last 30 days, this week as a table, open tasks, things done this month).
- `pages/2027.md`: a year page for three goals, quarters and a list of your weekly reviews.
- `journals/2027_01_01.md`: one example day so you can see the queries return something. Delete it whenever.

## Use it in Logseq

1. Download or clone this repo: `git clone https://github.com/bmikaili/journal-2027-graph`
2. In Logseq: Add a graph, pick the folder.
3. Open today's journal. The Daily template is inserted on its own. For a weekly review, make a page, type `/Template` and pick "Weekly review".

If you already have a graph, copy `pages/Templates.md` and `pages/Habits.md` into it and add `:default-templates {:journals "Daily"}` to your own `config.edn`. Don't overwrite your config with this one.

Habits are block properties like `move:: yes`. Change the names to whatever you track, then change them in `Habits.md` too.

## Use it in Obsidian

The files are plain Markdown, so the text, headings and tasks all show up fine. Things that are Logseq only:

- `{{query ...}}` and `#+BEGIN_QUERY` blocks show as plain text. Dataview can do similar queries if you want to port them.
- Logseq names journal files `2027_01_01.md`. Obsidian's Daily notes plugin defaults to `2027-01-01`. If you use both apps on the same folder, set Obsidian's date format to `YYYY_MM_DD` or point it at the `journals` folder and leave the names alone.
- Properties like `move:: yes` are Logseq syntax. Dataview reads `key:: value` inline fields too, so they still work there.

## On your phone

Nothing in this graph needs any particular app. I make Sumi, an iPhone and Mac outliner that opens Logseq and Obsidian folders in place, and I wrote up how this graph works with it at https://sumi.mikaili.io/2027-journal/ (my app, so I'm biased). Any app that reads a folder of Markdown files will do.

## Contributing

If there's a template you actually use every week, open an issue or a PR. Happy to add it.
