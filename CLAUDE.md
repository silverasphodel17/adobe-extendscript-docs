# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This workspace is for building Adobe Premiere Pro automation plugins using **CEP (Common Extensibility Platform)** with **ExtendScript**, with a primary focus on importing and programmatically modifying **MoGRT (Motion Graphics Template)** files.

> **Important:** As of Premiere Pro 25.6 (Nov 2025), CEP has been superseded by UXP. CEP is still supported and we are using it here. New plugins should eventually migrate to UXP.

---

## Plugin Installation & Testing

There is no build step. CEP panels are loaded directly from the filesystem.

**1. Enable unsigned panel loading (Mac) — do once per CEP version:**
```bash
defaults write ~/Library/Preferences/com.adobe.CSXS.12.plist PlayerDebugMode 1
# Then relaunch Finder
```

**2. Symlink or copy your plugin folder into the CEP extensions directory:**
```bash
# Mac
ln -s /Users/sid10/claudecode/DSU/ExtendScript/plugins/MyPlugin \
      "/Library/Application Support/Adobe/CEP/extensions/MyPlugin"

# Windows
C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\
```

**3. Relaunch Premiere Pro** — the panel appears under Window > Extensions.

**4. To reload JSX changes** without restarting Premiere Pro, use the Dev Console or call the JSX from the panel's browser console via `csInterface.evalScript(...)`.

**CEP logs (for debugging panel-side JS errors):**
```
Mac:     /Library/Logs/CSXS/csxs11-PPRO.log
Windows: %AppData%\Local\Temp\csxs11-PPRO.log
```

**Enable verbose CEP logging:**
```bash
defaults write ~/Library/Preferences/com.adobe.CSXS.11.plist LogLevel 6
```

**ExtendScript debugging:** Use VSCode with the [Adobe ExtendScript Debugger extension](https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug). Set target application to "Premiere Pro".

---

## Architecture of a CEP Plugin

A CEP plugin has two distinct execution contexts that communicate via `csInterface.evalScript()`:

```
plugin/
├── CSXS/
│   └── manifest.xml       # Extension ID, host app, CEP version
├── index.html             # Panel UI (runs in Chromium, browser JS)
├── main.js                # Browser-side JS — calls csInterface.evalScript()
├── CSInterface.js          # Adobe's CEP bridge library (copy from repo/CEP-Resources)
└── host.jsx               # ExtendScript — runs inside Premiere Pro's JS engine
```

**Browser JS → ExtendScript bridge:**
```js
// main.js (browser side)
csInterface.evalScript('myNamespace.doSomething("arg")', function(result) {
    console.log(result); // result is always a string
});
```

**ExtendScript side must use ES3 syntax** (no arrow functions, no `const`/`let`, no template literals). The engine is based on JavaScript 1.5.

---

## Core MoGRT API

All MoGRT operations happen in `host.jsx` (ExtendScript):

```js
// Import a .mogrt file into the active sequence at playhead position
var seq = app.project.activeSequence;
var trackItem = seq.importMGT(
    "/absolute/path/to/file.mogrt",  // fsName (not URL)
    seq.getPlayerPosition().ticks,   // insert time in ticks
    0,                               // video track index offset
    0                                // audio track index offset
);

// Access and modify its parameters
var comp = trackItem.getMGTComponent();
var params = comp.properties;

// By display name (most reliable for text fields)
var textParam = params.getParamForDisplayName("Source Text");
textParam.setValue("My new text");

// Iterate all params to discover names
for (var i = 0; i < params.numItems; i++) {
    $.writeln(params[i].displayName + ": " + params[i].getValue());
}
```

**Reading MoGRTs already on the timeline (no import):**
```js
var clip = app.project.activeSequence.videoTracks[0].clips[0];
var comp = clip.getMGTComponent();
```

**Note:** `getValue()` on text params may return a JSON string in some Premiere versions. Parse it if needed:
```js
var raw = textParam.getValue();
var val = (typeof raw === "string" && raw[0] === "{") ? JSON.parse(raw) : raw;
```

**Checking if a clip is a MoGRT** (QEDom approach, more reliable):
```js
app.enableQE();
var qeClip = qe.project.getActiveSequence().getVideoTrackAt(0).getItemAt(0);
for (var i = 0; i < qeClip.numComponents; i++) {
    if (qeClip.getComponentAt(i).name === "Graphic Parameters") { /* it's a mogrt */ }
}
```

---

## Key Reference Files in This Repo

| What you need | Where to look |
|---|---|
| Full MoGRT import + text edit example | `repo/Samples/PProPanel/jsx/PPRO/Premiere.jsx` line ~1865 |
| MoGRT replace tool (QEDom approach) | `repo/QUICK_MOGRT_REPLACE_TOOL_CEP/jsx/extendScript.jsx` |
| Reading MoGRTs already on timeline | `repo/pr-access-mogrts/access mogrts in pr.jsx` |
| 269 ExtendScript tool implementations | `repo/premiere-pro-mcp/cep-plugin/host.jsx` |
| Minimal CEP panel structure | `repo/ExtendScript-Adobe-Premiere-Pro-Template/` |
| CEP manifest schema | `repo/CEP-Resources/CEP_11.x/` |
| Full Premiere Pro scripting API (offline) | `docs/ppro_scripting_FULL.html` |
| ExtendScript language reference (offline) | `docs/extendscript_core/extendscript_tools_guide_FULL.html` |
| CSInterface.js (CEP bridge) | `docs/cep_docs/CSInterface_v11.js` |

---

## manifest.xml Minimum Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ExtensionManifest Version="5.0" ExtensionBundleId="com.yourco.yourpanel"
  ExtensionBundleVersion="1.0.0">
  <ExtensionList>
    <Extension Id="com.yourco.yourpanel" Version="1.0.0" />
  </ExtensionList>
  <ExecutionEnvironment>
    <HostList>
      <Host Name="PPRO" Version="9.0" />
    </HostList>
    <LocaleList><Locale Code="All" /></LocaleList>
    <RequiredRuntimeList>
      <RequiredRuntime Name="CSXS" Version="6.0" />
    </RequiredRuntimeList>
  </ExecutionEnvironment>
  <DispatchInfoList>
    <Extension Id="com.yourco.yourpanel">
      <DispatchInfo>
        <Resources>
          <MainPath>./index.html</MainPath>
          <ScriptPath>./host.jsx</ScriptPath>
        </Resources>
        <Lifecycle><AutoVisible>true</AutoVisible></Lifecycle>
        <UI>
          <Type>Panel</Type>
          <Menu>Your Panel Name</Menu>
        </UI>
      </DispatchInfo>
    </Extension>
  </DispatchInfoList>
</ExtensionManifest>
```

---

## ExtendScript Gotchas

- **Ticks vs seconds:** All time values use ticks (1 second = 254016000000 ticks). Use `myTime.seconds` or `new Time(); t.seconds = 5;` to convert.
- **File paths:** Use `File` object's `.fsName` property for native paths. Never pass URLs to `importMGT`.
- **No `console.log`:** Use `$.writeln()` for ExtendScript logging (appears in ESTK/VSCode debug console).
- **String returns:** `csInterface.evalScript` always returns a string. Serialize objects with `JSON.stringify()` and parse on the browser side.
- **QEDom vs official API:** `app.enableQE()` gives access to `qe.*` — an undocumented but powerful internal API. More capable for MoGRT manipulation but less stable across versions.

---

## Documentation Updates

If a code example from `docs/` or `repo/` is confirmed not working during testing, update the relevant source file immediately rather than leaving stale content.
