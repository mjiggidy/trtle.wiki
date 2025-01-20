# TRT Calculator Feature

The **TRT Calculator** in *Lil' Bin Boy* is an advanced tool tailored for editorial professionals using **Avid Media Composer**. It optimizes sequence management, streamlines Total Running Time (TRT) calculations, and facilitates efficient reporting for complex workflows.

---

## Importing Sequences

You can load sequences into *Lil' Bin Boy* by either dragging `.avb` files into the main window or using the **"Add From Bins..."** button. The software automatically remembers your loaded bins, reloading them when you restart the program to ensure your sequences are always current. Choose from two import modes:

- **One Sequence Per Bin**: This mode imports only the most recent sequence from each bin, based on user-defined criteria. It’s ideal for keeping your project streamlined and up-to-date.
- **All Sequences In Bin**: This option loads all sequences from the selected bins, providing comprehensive access when needed.

These options allow you to customize the importing process to fit your workflow, ensuring you always have the right data at your fingertips.

---

## Organizing Sequences

Imported sequences appear in a flexible and customizable **list view**, designed to give you quick access to essential details. Key columns include:

- **Trimmed Duration**: Displays the sequence duration after applying head and tail trims.
- **Head/Tail Trim Amounts**: Shows how much was trimmed from the sequence start and end. Icons indicate whether a fixed duration or a matched marker was used, with additional details available on hover.
- **Start/FFOA/LFOA Timecodes**: Displays start timecode, First Frame of Action (FFOA), and Last Frame of Action (LFOA) in both timecode and Feet + Frames formats.
- **Bin Source and Lock Status**: Identifies the originating bin and whether it was locked during import.
- **Clip Color**: Displays the color assigned to the sequence in the Avid bin.

Right-click any column header to choose visible columns or rearrange them. Sorting sequences by any column is as simple as clicking its header, giving you full control over how data is displayed.

---

## Timeline Visualization

The **timeline view** provides a visual representation of your sequences arranged as a "longplay." Each sequence is displayed in order, with its start timecode and relative size shown. This view is invaluable for identifying structural imbalances, comparing durations, and making informed decisions about reel adjustments or rebalancing.

---

## Trim Controls and Statistics

The **summary box**, located below the timeline, offers a concise overview of the Total Running Length in **Feet + Frames (F+F)** and Total Running Time in **timecode** format. These values can be copied directly for use in other applications.

To refine TRT calculations, use the **trim controls**, which provide two key configuration options:

- **Fixed Trim Duration**: Specify a preset duration to trim from the head or tail of each sequence.
- **Marker Matching**: Define criteria for identifying markers in Avid, such as marker color, comments, or author. Presets allow you to reuse matching rules for consistency. When a marker match is found, it overrides the fixed trim duration.

For scenarios requiring non-standard trims, like skipping temporary slates or excluding end credits, these options ensure precision without manual adjustments. Additionally, the **Total Running Adjustment** field lets you apply a global tweak to the final TRT calculation without altering individual sequence data.

---

## Exporting Data

The **"Export As..."** button enables you to save sequence data in multiple formats:

- **TSV/CSV**: Exports the current list view, reflecting visible columns, their order, and applied sorting.
- **JSON**: Includes all sequence data, both visible and hidden, making it ideal for integration into advanced workflows or custom pipelines.

Make sure to configure the list view before exporting to ensure the output matches your desired format.

---

## Snapshots Viewer

The **Snapshots Viewer** allows you to save, manage, and compare snapshots of your sequence list and TRT data. Snapshots freeze your data at a specific moment, making them essential for tracking changes or archiving key milestones.

The left panel lists saved snapshots with details such as:

- **Clip Color**: User-assigned for quick visual identification.
- **Label**: A custom name for the snapshot.
- **Date**: The time the snapshot was saved.
- **TRT**: The total running time in timecode format.

The top entry, labeled **Current**, always reflects the active state of your sequence list. Selecting a snapshot reveals its details in the right panel, which includes:

- Clip color, label, and date.
- A breakdown of sequences and their durations.
- Combined TRT in timecode and Feet + Frames formats.

When multiple snapshots are selected, the status bar at the bottom displays the change in TRT between the oldest and newest snapshots. For example:

> *"Duration from **Preview 1** to **Preview 3** changed by +00:00:15:23"*

---

## Conclusion

The **TRT Calculator** in *Lil' Bin Boy* is an indispensable tool for editorial workflows, offering intuitive sequence importing, precise trim controls, detailed timeline visualization, and robust export options. Whether managing reels, preparing reports, or tracking changes, it ensures efficiency and accuracy in every step of the process.

