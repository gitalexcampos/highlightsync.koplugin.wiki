# 🔧 Troubleshooting: Non-Touch Devices (Kindle 3 / Keyboard)

If you are using a device without a touchscreen (like the Kindle 3 Keyboard), you might find it difficult to trigger the "Long Press" gesture required to select the synchronization folder via the UI.

Here are two solutions to fix this:

## Method 1: The Hardware Button (Easier)

KOReader often maps the "Long Press" gesture to physical buttons on older devices.

1. Open the File Browser in KOReader.
2. Navigate to the folder you want to use for sync.
3. Instead of quickly clicking the central button (Select/Enter), **press and hold it down for 1-2 seconds**.
4. This should trigger the context menu, allowing you to select the folder.

---

## Method 2: Manual Configuration (Failsafe)

If the button method does not work, you can manually define the folder path by editing the main configuration file.

> **⚠️ Warning:** Be careful when editing Lua files. Missing a comma or a quote can prevent KOReader from starting. We recommend using a code editor like **Notepad++** or **VS Code** (not the default Windows Notepad).

### Steps:

1. Connect your Kindle to your PC via USB.
2. Navigate to the `koreader/settings/` folder on the device storage.
3. Open the file named `settings.reader.lua`.
4. Press `Ctrl+F` and search for the block: `["highlight_sync"]`.
5. Inside that block, locate the `["url"]` field inside the `["sync_server"]` table.

It should look like the structure below. **You only need to edit the `["url"]` line:**

```lua
    ["highlight_sync"] = {
        ["is_enabled"] = true,
        ["sync_server"] = {
            ["address"] = "[https://app.koofr.net/dav/koofr](https://app.koofr.net/dav/koofr)",
            ["name"] = "koofr",
            ["password"] = "YOUR_PASSWORD",
            ["type"] = "webdav",
            ["username"] = "your_email@example.com",
            
            -- 👇 EDIT THIS LINE WITH YOUR DESIRED FOLDER PATH
            ["url"] = "Books/Highlights", 
        },
    },
```

Important Notes:
Path Format: Ensure you use standard slashes /.

Syntax: Keep the double quotes "" around the path.

Comma: Do not forget the comma , at the end of the line.

Final Step: Save the file and restart your Kindle/KOReader for the changes to take effect.