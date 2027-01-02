+++
title = "Weekly tasks and notes with Obsidian's daily notes plugin"
description = """\
  How I use Obsidian's daily notes plugin for tasks and notes, and why weekly notes with ISO week dates work better for me. \
  """
date = 2027-01-02T12:26:56+01:00
draft = false
+++

After years of experimentation with different tools and productivity frameworks, I ended up relying on [Obsidian][1] for keeping not just notes, but also to-dos.
It comes with [a daily notes plugin][2] that fits well in such a case.

<!--more-->

## Daily Notes

The workflow is simple.
Each day I create a new daily note with two sections: tasks and notes.
Any unfinished tasks from the previous day are either dropped or moved over to the new day.

The plugin supports templates.
I keep the template as simple as possible.

{{% figure caption="templates/daily.md" %}}

  ```markdown
  # Daily: {{date:YYYY-MM-DD}}
  
  ## Tasks
  
  - [ ] TODO
  
  ## Notes
  
  None.  
  ```

{{% /figure %}}

### Problem

Because in my case one day is usually not enough to complete some tasks or collect notes, I have to regularly move unfinished tasks to the new day and remove an empty and, therefore, nonsensical notes section.

The solution is simple: if one day is too short as a time unit, use the week as the next unit.

## Weekly Notes

The Obsidian daily plugin has a brilliant design.
It organizes notes into folders using the date format feature.
The formatting options include anything supported by [Moment.js][3].

For weekly notes I use `GGGG/GGGG-[W]WW` as the date format and keep files in the `weeklies` directory.
Example: `weeklies/2026/2026-W53.md`

The only change in the template is the argument for the `date` function.

{{% figure caption="templates/weekly.md" %}}

  ```markdown
  # Weekly: {{date:GGGG-[W]WW}}
  
  ## Tasks
  
  - [ ] TODO
  
  ## Notes
  
  None.  
  ```

{{% /figure %}}

"Open today's daily note" from the command palette works as expected and opens the weekly note for the current week.

## Bonus

Wikipedia lists several [advantages][4] of using week dates.
Some of them are definitely useful for weekly notes.

[1]: <https://obsidian.md/>
[2]: <https://obsidian.md/help/plugins/daily-notes>
[3]: <https://momentjs.com/docs/#/displaying/format/>
[4]: <https://en.wikipedia.org/wiki/ISO_week_date#Advantages>
