# Everything-LuaRT

> Extend Everything with powerful, lightweight LuaRT scripting and custom plugins.

---

## 📖 Overview

**Everything-LuaRT** is an extensibility plugin for Voidtools Everything that embeds the [LuaRT](https://www.luart.org/) runtime. It enables users and developers to write lightweight Lua scripts to automate workflows, build custom UI actions, interface with Windows APIs, and create modular extensions without writing C/C++ code.

---

## ✨ Features

- **Full Everything SDK Support:** Seamlessly interact with Everything's core engine, event loops, and native Plugin SDK APIs directly from Lua.
- **Custom Menu Extensions:** Easily inject custom items and submenus into Everything's main menu, context menus, and result-list actions.
- **Extensible Search Commands:** Define custom search keywords, prefix commands, and query macros to dynamically filter and process search results.
- **LuaRT Powered:** Write clean, modern Lua scripts with direct access to Windows APIs, GUI widgets, file systems, and system utilities.
- **Lightweight & Blazing Fast:** Minimal resource overhead that preserves Everything's lightning-fast performance.
- **Modular Plugin System:** Drop `.lua` script files into the scripts directory to instantly load or update extensions without recompiling.

---

## 🚀 Installation

1. **Download:** Grab the latest release package (`.zip`) from the [Releases](https://github.com/your-username/your-repo/releases) page.
2. **Extract & Copy:** Copy the `Plugins` directory from the downloaded archive and paste/overwrite it into your **Everything installation directory** (e.g., `C:\Program Files\Everything` or your portable folder).
3. **Restart Everything:** Completely exit Everything (right-click the tray icon and select **Exit**), then restart Everything for the changes to take effect.

```text
Everything Installation Directory/
├── Everything.exe
├── Everything.ini
└── Plugins/               <-- Copy and overwrite this folder
    ├── luart_plugin.dll
    └── lua/
        └── main.lua
        └── ...
    └── ...
```


## 🛠️ Usage & Writing Scripts

Place your custom `.lua` scripts into the designated scripts folder inside `Plugins/lua/`:

```lua
-- main.lua is main file
```
