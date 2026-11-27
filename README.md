# mrbuho-O

I build CSV tools for localization teams and track down bugs in Windows command-line tools. When I report a crash, I include the command that makes it happen.

### Open-source contributions

- My Datasette patch adds an optional relevance sort. In this gear catalogue, searching for `headlamp` brings three headlamps onto the first page. [Before and after](https://github.com/mrbuho-O/datasette/tree/8f222cba04cdc33b361f2f010757962d88c280e9/demos/ranked-catalogue) · [Upstream pull request](https://github.com/simonw/datasette/pull/3132)
- cmd2 merged my fix for terminal title updates. A background thread can change the title while another prompt is drawing to the same terminal. [Merged pull request](https://github.com/python-cmd2/cmd2/pull/1837)

### Which dialogue lines changed?

VO Revision Desk compares two dialogue CSVs by line ID and language before a voice-over review. For example, if English line `L14` goes from "Wait here" to "Wait inside", it shows up as changed even if the editor also moved the row.

The free trial includes a fictional script. It runs locally in desktop Chrome and accepts up to 20 dialogue rows per file.

[View the free VO Revision Desk trial](https://mrbuho-o.itch.io/vo-csv-compatibility-trial)

### Handling malformed CSV

I wrote a Node.js parser that reads quoted fields and reports malformed records. I checked its output against a reference implementation on six published practice cases and 50,020 generated edge cases.

[Inspect the parser and run it locally](https://github.com/mrbuho-O/csv-reader-spans)

<details>
<summary>A sample cases.json for the parser</summary>

This CSV row has two fields. The comma inside `"Wait, captain"` belongs to the dialogue.

```json
[{"input":{"text":"L14,\"Wait, captain\"","header":false}}]
```

</details>

### Why did `--version` work when `--help` crashed?

I traced the Lateralus crash to an arrow character that Windows-1252 couldn't encode. In PowerShell, I set Python's output encoding to Windows-1252 and redirected the help text to a file. The command failed. With UTF-8 it wrote the file successfully.

[Reproduce the crash in PowerShell](https://github.com/bad-antics/lateralus-lang/issues/477)

For a public question about similar work, [open an issue here](https://github.com/mrbuho-O/mrbuho-O/issues/new) with the file format or command you're working with.
