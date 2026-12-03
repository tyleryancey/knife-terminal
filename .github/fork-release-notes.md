Tyler's build of Knife Terminal: CW&T's 1.4.44, Eddie Cohen's fork and Andrew Zuckerman's fork merged into one app.

**From CW&T (through 1.4.44)**
- "Open Agent Here" on tabs and projects: one agent, or several debating until they agree; "Sign-in & Plans…" picks a plan login or an API key per agent.
- The footer's agent picker and model · effort menu for the active tab.
- Slash commands in the chat composer, files dropped on the chat view, auto-pick for questions, style profiles, VoiceOver support.
- Project descriptions no longer relaunch Claude in a loop (1.4.44).

**From Eddie's fork**
- Sidebar folders (nested), folders from disk, open tabs grouped by repo under active / dormant with a "+" per group, a project's recent Claude chats under it, flag for review.
- claude on / off for new tabs, a prompt rail beside Claude tabs, saved prompts and a clipboard pile, editing typed text like a text field, text size per terminal.
- The session board: every live session on one screen.
- Knife 2: `make install-mac-2` builds a second app for another Claude Code account.
- Fixes for freezes with many tabs open.

**From Andrew's fork**
- The session board grouped by sidebar folder, Claude's menus answered right on the card, bigger cards, keyboard control.
- An installer script that backs up the current app and restores it if the new one won't open.

**Not notarized.** Unzip, drag to Applications, then right-click → Open the first time (or System Settings → Privacy & Security → Open Anyway). If macOS says the app is damaged, run `xattr -dr com.apple.quarantine "/Applications/Knife Terminal.app"`.

This build has no iCloud entitlement, so the iPhone mirror, phone pushes and session invites are off. It does not update itself to CW&T's, Eddie's or Andrew's releases; new builds are posted here.
