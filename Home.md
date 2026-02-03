Welcome to the highlightsync.koplugin wiki!

## 🔧 Troubleshooting: Non-Touch Devices (Kindle 3/Keyboard)
If you are using a device without a touchscreen (like the Kindle 3 Keyboard), you might find it difficult to trigger the "Long Press" gesture required to select the synchronization folder.

Here are two solutions to fix this:

### Method 1: The Hardware Button (Recommended)
KOReader often maps the "Long Press" gesture to physical buttons on older devices.

Open the File Browser in KOReader.

Navigate to the folder you want to use for sync.

Instead of quickly clicking the central button (Select/Enter), press and hold it down for 1-2 seconds.

This should trigger the selection context menu.

### Method 2: Manual Configuration (Failsafe)
If the button method does not work, you can manually define the folder path by editing the configuration file.

⚠️ Warning: Be careful when editing Lua files. Missing a comma or a quote can prevent KOReader from starting. Use a proper text editor like Notepad++ or VS Code.

Connect your Kindle to your PC via USB.

Navigate to the koreader/settings/ folder.

Open the file named settings.reader.lua.

Press Ctrl+F and search for the block: ["highlight_sync"].

Inside that block, locate the ["url"] field inside ["sync_server"] and edit it manually to your desired path.

It should look like this:

`["highlight_sync"] = {
        ["is_enabled"] = true,
        ["sync_server"] = {
            ["address"] = "https://app.koofr.net/dav/Koofr",
            ["name"] = "koofr",
            ["password"] = "YOUR_PASSWORD_HERE",
            ["type"] = "webdav",
            ["username"] = "your_email@example.com",
            
            -- EDIT THIS LINE BELOW WITH YOUR FOLDER PATH:
            ["url"] = "Books/Highlights", 
        },
    },`

Note: Ensure you keep the straight quotes "" around the path and the comma , at the end of the line.

Save the file and restart KOReader.