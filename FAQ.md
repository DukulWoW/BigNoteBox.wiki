# ❓ FAQ

Answers to the questions that come up most. If yours is not here, see [Bugs & Feature Requests](Bugs-and-Feature-Requests).

---

## 📦 Basics

### Why are there two addons, BigNoteBox and BigNoteBoxDB?
**BigNoteBoxDB** holds your notes. **BigNoteBox** is the addon itself and holds your settings. Keeping them apart means your notes are safe when you reset your settings, update the addon, or turn BigNoteBox off for a while.

Both come in the same download and both must be enabled. If BigNoteBoxDB is turned off, BigNoteBox tells you so, and your notes come back as soon as you enable it again and reload.

### Do I need BigChatBox?
No. BigNoteBox works on its own. With [BigChatBox](https://www.curseforge.com/wow/addons/bigchatbox) installed you can also send notes line by line to any chat channel, or push them into BigChatBox's multiline editor before sending.

### How do I open BigNoteBox?
Any of these:
- The minimap button
- The keybind, **Ctrl+N** by default (change it in WoW's Key Bindings, under BigNoteBox)
- `/bnb` in chat

Other commands: `/bnb new` creates a note, `/bnb config` opens the settings.

### Does it work in WoW Classic?
Not at the moment. BigNoteBox supports **Retail** and **WoW: Forever**.

---

## 💾 Your Data

### Where are my notes saved?
In WoW's SavedVariables folder, one file per addon:

```text
World of Warcraft/_retail_/WTF/Account/<ACCOUNT>/SavedVariables/BigNoteBoxDB.lua   (your notes)
World of Warcraft/_retail_/WTF/Account/<ACCOUNT>/SavedVariables/BigNoteBox.lua     (your settings)
```

Notes are account-wide, so every character on the account sees them. Each note can also be set to one character only.

### How do I back up my notes?
Use the JSON export: it keeps everything and can be imported again. Markdown and HTML exports are there too, for reading your notes outside the game. See [Backup & Export](Backup-and-Export).

For a full backup, you can also copy the SavedVariables files above while WoW is closed.

### What happens if I uninstall BigNoteBox?
Your notes stay in the SavedVariables folder. Install BigNoteBox again and they come back. To delete them for good, remove the `BigNoteBox*.lua` files from that folder while WoW is closed.

### I reset my settings. Are my notes gone?
No. `/bnb reset` and **Reset Settings** in the Danger Zone only reset settings. Your notes are not touched.

### Can I bring my notes over from another notes addon?
Yes. BigNoteBox finds notes from these addons when you log in and offers to import them: Noteworthy II, TakeANote, Yet Another Notepad, Notepad, Notes, TinyPad, PurpleNotes, SimpleNote, QuickNotes, MyNotepad, AmmeNotepad and OneWoW Notes. See [Migration](Migration).

---

## ⚙️ Setup

### How do I run the setup wizard again?
Open the settings (`/bnb config`), go to the **Advanced** tab, click **Danger Zone!** and choose **Run Setup Again...**. Your notes and settings are not affected.

---

## 🌍 WoW: Forever

### Does BigNoteBox work on WoW: Forever?
There is a Forever version for testing, while BigNoteBox is being made ready for launch.

### Why are my notes gone every time I log in on the Forever beta?
A bug on Blizzard's side currently stops the Forever beta from loading any addon's saved data, so notes and settings are lost at every logout or reload. BigNoteBox shows a notice about this. Nothing can be done in the addon until Blizzard fixes it.

---

## 🌐 Languages

### Which languages are there?
English and Simplified Chinese. The current status of each language is in the [translation guide](https://github.com/DukulWoW/BigNoteBox/blob/main/CONTRIBUTING.md#translation-status).

### Text in my language shows as boxes
Choose the **WoW Default** font in the settings. It uses the font your WoW client already has for your language. On Chinese and Korean clients it is the default for new installs.

### Can I help translate?
Yes, please! See [Translating](Translating).
