Debug messages from Note Toolbar can help to diagnose issues.

## 1. Enable debugging

In Note Toolbar's settings, enable **Other → Debugging**. Once enabled:

**On desktop:**

1. Open the developer console (via Obsidian's menu: **View → Toggle Developer Tools**).
2. See the screenshot below: Make sure (1) the console is open (2) _Verbose_ is enabled (3) the console is cleared: 

<img width="600" src="https://github.com/user-attachments/assets/5705d2e1-7bf9-4951-84eb-a6040c828cae" />

**On mobile:**

- Note Toolbar `1.36` or later: Errors and warnings are shown in a **Note Toolbar errors** sidebar. When Debugging is enabled, debug messages appear there too.
- Note Toolbar `1.35` or earlier: To see debugging messages on mobile, use the [vConsole plugin ↗](https://github.com/zhouhua/obsidian-vconsole).

## 2. Take a screenshot or video

Reproduce your issue. When you take a screenshot or video, make sure to include the developer console on desktop, or use the export button in the **Note Toolbar errors** sidebar on mobile (Note Toolbar `1.36` or later). A video is always more helpful.

## 3. Log your issue

If you haven't already done so, please log your issue [on GitHub ↗](https://github.com/chrisgurney/obsidian-note-toolbar/issues/new/choose). You can use this [Google form ↗](https://forms.gle/xF1J6psjS3Kmie4z5) if you don't have a GitHub account.

## When finished debugging

Close the Developer Tools window on desktop, or close the **Note Toolbar errors** sidebar on mobile. Optionally turn off **Other → Debugging**.