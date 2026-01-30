# Macro Recording and Playback

> **Relevant source files**
> * [src/io/github/samera2022/mouse_macros/Localizer.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/Localizer.java)
> * [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java)
> * [src/io/github/samera2022/mouse_macros/manager/MacroManager.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java)
> * [src/io/github/samera2022/mouse_macros/util/FileUtil.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/util/FileUtil.java)

## Purpose and Scope

This document describes the core macro recording and playback functionality of MouseMacros. It covers the recording process that captures user input events, the playback engine that reproduces those events, and the file persistence mechanism that stores macros in `.mmc` files.

For details on specific components mentioned in this document:

* For the `MacroManager` class implementation, see [MacroManager](MacroManager)
* For global input capture with JNativeHook, see [Global Input Capture](Global-Input-Capture)
* For the `MouseAction` data structure, see [MouseAction Data Structure](MouseAction-Data-Structure)
* For `.mmc` file format specifications, see [Macro File Format (.mmc)](Macro-File-Format-(.mmc)))
* For configuration settings that affect macro behavior, see [Configuration and Settings](Configuration-Files-and-Settings)

---

## System Overview

The macro system consists of three primary subsystems: **event capture**, **action management**, and **file persistence**. The `MacroManager` class serves as the central orchestrator, maintaining recording and playback state while coordinating with `GlobalMouseListener` for event capture and `ConfigManager` for user preferences.

```mermaid
flowchart TD

JNativeHook["JNativeHook Library"]
GlobalMouseListener["GlobalMouseListener"]
MacroManager["MacroManager"]
ActionsList["actions: List<MouseAction>"]
RecordingState["recording: boolean"]
PlayingState["playing: boolean"]
PlayThread["playThread: Thread"]
ConfigManager["ConfigManager"]
Config["config.repeatTime<br>config.repeatDelay<br>config.enableQuickMode<br>config.enableDefaultStorage"]
MMCFiles["*.mmc files<br>(CSV format)"]
JFileChooser["JFileChooser<br>(save/load dialogs)"]
UserInput["User Input<br>(mouse/keyboard)"]
Hotkeys["Hotkeys<br>(F2/F3/F4/F5)"]

UserInput --> JNativeHook
Hotkeys --> GlobalMouseListener
GlobalMouseListener --> MacroManager
GlobalMouseListener --> MacroManager
GlobalMouseListener --> MacroManager
GlobalMouseListener --> MacroManager
GlobalMouseListener --> MacroManager
MacroManager --> ConfigManager
MacroManager --> JFileChooser
MacroManager --> JFileChooser

subgraph subGraph4 ["User Actions"]
    UserInput
    Hotkeys
end

subgraph subGraph3 ["File System"]
    MMCFiles
    JFileChooser
    JFileChooser --> MMCFiles
end

subgraph Configuration ["Configuration"]
    ConfigManager
    Config
    ConfigManager --> Config
end

subgraph subGraph1 ["Core Management"]
    MacroManager
    ActionsList
    RecordingState
    PlayingState
    PlayThread
    MacroManager --> ActionsList
    MacroManager --> RecordingState
    MacroManager --> PlayingState
    MacroManager --> PlayThread
end

subgraph subGraph0 ["Event Capture Layer"]
    JNativeHook
    GlobalMouseListener
    JNativeHook --> GlobalMouseListener
end
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L1-L256](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L1-L256), [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L1-L194](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L1-L194)

---

## Recording Lifecycle

### State Management

The `MacroManager` class maintains recording state through three static fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `recording` | `boolean` | Indicates whether recording is active |
| `actions` | `List<MouseAction>` | Stores captured events during recording |
| `lastTime` | `long` | Timestamp of the last recorded event (milliseconds) |

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L18-L21](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L18-L21)

### Recording Flow

```mermaid
sequenceDiagram
  participant User
  participant GlobalMouseListener
  participant MacroManager
  participant ActionsList
  participant LogManager

  User->>GlobalMouseListener: "Press F2"
  GlobalMouseListener->>GlobalMouseListener: "nativeKeyPressed(F2)"
  GlobalMouseListener->>MacroManager: "startRecording()"
  MacroManager->>ActionsList: "clear()"
  MacroManager->>MacroManager: "recording = true"
  MacroManager->>MacroManager: "lastTime = currentTimeMillis()"
  MacroManager->>LogManager: "log('Recording started')"
  loop ["During Recording"]
    User->>GlobalMouseListener: "Mouse/Keyboard Event"
    GlobalMouseListener->>GlobalMouseListener: "Check: isRecording() && !inHotKeyDialog"
    GlobalMouseListener->>GlobalMouseListener: "Normalize coordinates
    GlobalMouseListener->>GlobalMouseListener: (ScreenUtil)"
    GlobalMouseListener->>GlobalMouseListener: "Convert button codes
    GlobalMouseListener->>MacroManager: (JNativeHook → AWT)"
    MacroManager->>ActionsList: "Calculate delay = now - lastTime"
    MacroManager->>MacroManager: "recordAction(MouseAction)"
    MacroManager->>LogManager: "add(action)"
  end
  User->>GlobalMouseListener: "lastTime = now"
  GlobalMouseListener->>GlobalMouseListener: "log(event details)"
  GlobalMouseListener->>MacroManager: "Press F3"
  MacroManager->>MacroManager: "nativeKeyPressed(F3)"
  MacroManager->>LogManager: "stopRecording()"
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L24-L34](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L24-L34), [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L32-L49](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L32-L49)

### Event Type Recording

The `GlobalMouseListener` captures six categories of events during recording:

| Event Type | Method | MouseAction.type | Details |
| --- | --- | --- | --- |
| Mouse Move | `nativeMouseMoved()` | `0` | Distance threshold: 5 pixels, max delay: 100ms |
| Mouse Press | `nativeMousePressed()` | `1` | Button code converted: JNativeHook→AWT |
| Mouse Release | `nativeMouseReleased()` | `2` | Button code converted: JNativeHook→AWT |
| Mouse Wheel | `nativeMouseWheelMoved()` | `3` | Records `wheelRotation` amount |
| Key Press | `nativeKeyPressed()` | `10` | Both JNativeHook and AWT key codes stored |
| Key Release | `nativeKeyReleased()` | `11` | Both JNativeHook and AWT key codes stored |

**Sources:** [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L66-L127](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L66-L127)

### Coordinate Normalization

Mouse coordinates are normalized to a virtual screen origin using `ScreenUtil.normalizeToVirtualOrigin()`. This ensures macros work correctly across multi-monitor setups and different screen arrangements.

**Sources:** [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L68-L119](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L68-L119)

### Button Code Translation

JNativeHook uses non-standard mouse button mappings that must be converted to AWT standard:

```
JNativeHook → AWT Translation:
  1 (left)   → 1 (left)
  2 (right)  → 3 (right)
  3 (middle) → 2 (middle)
```

**Sources:** [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L70-L86](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L70-L86)

### Hotkey Detection Guard

Recording checks `HotkeyDialog.inHotKeyDialog` to prevent capturing events during hotkey configuration dialogs. This prevents the macro system from recording its own configuration UI interactions.

**Sources:** [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L33-L118](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L33-L118)

---

## Playback Execution

### Playback State Management

Playback executes in a separate thread to avoid blocking the UI. The `MacroManager` maintains playback state through:

| Field | Type | Purpose |
| --- | --- | --- |
| `playing` | `boolean` | Indicates whether playback is active |
| `playThread` | `Thread` | The thread executing playback actions |

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L19-L22](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L19-L22)

### Playback Flow with Configuration Integration

```mermaid
sequenceDiagram
  participant User
  participant GlobalMouseListener
  participant MacroManager
  participant ConfigManager
  participant PlayThread
  participant MouseAction
  participant Robot
  participant LogManager

  User->>GlobalMouseListener: "Press F4"
  GlobalMouseListener->>MacroManager: "play()"
  MacroManager->>MacroManager: "Check: actions.isEmpty()"
  MacroManager->>MacroManager: "playing = true"
  MacroManager->>PlayThread: "new Thread()"
  loop ["Quick Mode
    PlayThread->>PlayThread: "Check: !playing || interrupted()"
    PlayThread->>PlayThread: "Check: !playing || interrupted()"
    PlayThread->>ConfigManager: "Read config.enableQuickMode"
    PlayThread->>PlayThread: "sleepTime = action.delay"
    PlayThread->>PlayThread: "Sleep in 50ms chunks
    PlayThread->>PlayThread: (allows interrupt)"
    PlayThread->>MouseAction: "sleepTime = 0"
    MouseAction->>Robot: "action.perform()"
    PlayThread->>ConfigManager: "Execute mouse/keyboard action"
    PlayThread->>PlayThread: "Read config.repeatDelay"
  end
  PlayThread->>MacroManager: "Sleep repeatDelay seconds
  PlayThread->>MacroManager: (in 50ms chunks)"
  PlayThread->>LogManager: "playing = false"
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L36-L93](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L36-L93)

### Configuration-Driven Playback Behavior

The playback system respects three configuration settings from `ConfigManager.config`:

| Setting | Type | Effect |
| --- | --- | --- |
| `enableQuickMode` | `boolean` | When `true`, ignores recorded delays (line 53) |
| `repeatTime` | `int` | Number of times to execute the entire macro sequence (line 45) |
| `repeatDelay` | `double` | Delay in seconds between repetitions (lines 68-80) |

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L45-L80](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L45-L80)

### Interruptible Sleep Implementation

Playback uses a chunked sleep strategy to allow responsive abortion:

```
sleepTime = action.delay (or 0 in quick mode)
slept = 0
while slept < sleepTime:
    if !playing or interrupted: return
    toSleep = min(50ms, sleepTime - slept)
    Thread.sleep(toSleep)
    slept += toSleep
```

This pattern appears three times in `play()`:

1. Action delay sleep (lines 54-63)
2. Repeat delay sleep (lines 72-79)

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L54-L79](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L54-L79)

### Playback Abortion

The `abort()` method provides immediate termination:

```
abort():
    playing = false
    if playThread != null and isAlive:
        playThread.interrupt()
```

When the user presses F5 during playback, `GlobalMouseListener` calls `MacroManager.abort()`, which sets `playing=false` and interrupts the thread. The chunked sleep pattern detects this on the next 50ms iteration.

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L103-L108](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L103-L108), [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L39-L41](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L39-L41)

---

## File Persistence

### Save Operation

```mermaid
flowchart TD

Start["User clicks Save Button"]
CreateChooser["Create JFileChooser"]
CheckDefaultStorage["ConfigManager.config<br>.enableDefaultStorage?"]
UseDefault["Set directory:<br>config.defaultMmcStoragePath"]
UseCache["Set directory:<br>cache.lastSaveDirectory"]
ApplyFilter["Apply FileConsts.MMC_FILTER"]
ShowDialog["chooser.showSaveDialog()"]
CheckResult["User approved?"]
End["End"]
GetFile["selectedFile = chooser.getSelectedFile()"]
CheckExt["Filename ends<br>with '.mmc'?"]
AppendExt["selectedFile += '.mmc'"]
UpdateCache["Update cache.lastSaveDirectory"]
SyncCache["cache.lastLoadDirectory<br>is empty?"]
SyncLoad["Set lastLoadDirectory<br>= lastSaveDirectory"]
WriteFile["Open PrintWriter (UTF-8)"]
WriteLoop["Loop through actions"]
WriteLine["Write CSV line:<br>x,y,type,button,delay,<br>wheelAmount,keyCode,awtKeyCode"]
MoreActions["More actions?"]
LogSuccess["Log success message"]

Start --> CreateChooser
CreateChooser --> CheckDefaultStorage
CheckDefaultStorage --> UseDefault
CheckDefaultStorage --> UseCache
UseDefault --> ApplyFilter
UseCache --> ApplyFilter
ApplyFilter --> ShowDialog
ShowDialog --> CheckResult
CheckResult --> End
CheckResult --> GetFile
GetFile --> CheckExt
CheckExt --> AppendExt
CheckExt --> UpdateCache
AppendExt --> UpdateCache
UpdateCache --> SyncCache
SyncCache --> SyncLoad
SyncCache --> WriteFile
SyncLoad --> WriteFile
WriteFile --> WriteLoop
WriteLoop --> WriteLine
WriteLine --> MoreActions
MoreActions --> WriteLoop
MoreActions --> LogSuccess
LogSuccess --> End
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L129-L169](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L129-L169)

### File Format Structure

The `.mmc` file format is a CSV-based text file with UTF-8 encoding. Each line represents one `MouseAction`:

```
x,y,type,button,delay,wheelAmount,keyCode,awtKeyCode
```

**Example .mmc File Content:**

```
512,384,0,0,0,0,0,0
512,384,1,1,50,0,0,0
512,384,2,1,100,0,0,0
512,384,3,0,50,1,0,0
0,0,10,0,200,0,65,65
0,0,11,0,50,0,65,65
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L160-L163](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L160-L163)

### Load Operation with Version Detection

```mermaid
flowchart TD

Start["User clicks Load Button"]
CreateChooser["Create JFileChooser"]
CheckDefaultStorage["config.enableDefaultStorage?"]
UseDefault["Set directory:<br>config.defaultMmcStoragePath"]
UseCache["Set directory:<br>cache.lastLoadDirectory"]
ShowDialog["chooser.showOpenDialog()"]
CheckResult["User approved?"]
End["End"]
UpdateCache["Update cache.lastLoadDirectory"]
OpenFile["Open BufferedReader (UTF-8)"]
ClearActions["actions.clear()"]
ReadLoop["Read line"]
CheckLine["Line exists?"]
LogComplete["Log 'Macro loaded: X actions'"]
SplitCSV["Split by comma"]
CheckLength["arr.length?"]
V4["Version 4 format<br>(all 8 fields)"]
V3["Version 3 format<br>(default awtKeyCode=0)"]
V2["Version 2 format<br>(default keyCode=0, awtKeyCode=0)"]
V1["Version 1 format<br>(default wheelAmount=0,<br>keyCode=0, awtKeyCode=0)"]
CreateAction["new MouseAction(...)"]
AddAction["actions.add(action)"]

Start --> CreateChooser
CreateChooser --> CheckDefaultStorage
CheckDefaultStorage --> UseDefault
CheckDefaultStorage --> UseCache
UseDefault --> ShowDialog
UseCache --> ShowDialog
ShowDialog --> CheckResult
CheckResult --> End
CheckResult --> UpdateCache
UpdateCache --> OpenFile
OpenFile --> ClearActions
ClearActions --> ReadLoop
ReadLoop --> CheckLine
CheckLine --> LogComplete
CheckLine --> SplitCSV
SplitCSV --> CheckLength
CheckLength --> V4
CheckLength --> V3
CheckLength --> V2
CheckLength --> V1
V4 --> CreateAction
V3 --> CreateAction
V2 --> CreateAction
V1 --> CreateAction
CreateAction --> AddAction
AddAction --> ReadLoop
LogComplete --> End
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L171-L255](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L171-L255)

### Backward Compatibility Matrix

The loader supports four format versions through field count detection:

| Version | Field Count | Fields | Defaults Applied |
| --- | --- | --- | --- |
| 4 (Current) | 8 | x, y, type, button, delay, wheelAmount, keyCode, awtKeyCode | None |
| 3 | 7 | x, y, type, button, delay, wheelAmount, keyCode | `awtKeyCode=0` |
| 2 | 6 | x, y, type, button, delay, wheelAmount | `keyCode=0, awtKeyCode=0` |
| 1 (Legacy) | 5 | x, y, type, button, delay | `wheelAmount=0, keyCode=0, awtKeyCode=0` |

This design ensures macros created with older versions of MouseMacros remain functional when loaded in newer versions.

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L211-L245](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L211-L245)

### Path Resolution Strategy

File chooser initial directory follows a dual-strategy pattern:

**For Save Operations:**

1. If `config.enableDefaultStorage == true`: Use `config.defaultMmcStoragePath`
2. Otherwise: Use `cache.lastSaveDirectory`

**For Load Operations:**

1. If `config.enableDefaultStorage == true`: Use `config.defaultMmcStoragePath`
2. Otherwise: Use `cache.lastLoadDirectory`

After save/load, the cache is updated and synchronized: if the complementary cache entry (load when saving, save when loading) is empty, it's set to match the current operation's directory.

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L131-L199](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L131-L199)

---

## Integration Points

### Configuration Dependencies

The macro system reads configuration from `ConfigManager.config`:

| Configuration Key | Usage Location | Purpose |
| --- | --- | --- |
| `enableQuickMode` | `MacroManager.play()` line 53 | Determines whether to respect recorded delays |
| `repeatTime` | `MacroManager.play()` line 45 | Number of playback repetitions |
| `repeatDelay` | `MacroManager.play()` line 69 | Delay between repetitions (seconds) |
| `enableDefaultStorage` | `saveToFile()` line 131, `loadFromFile()` line 173 | Storage path resolution strategy |
| `defaultMmcStoragePath` | `saveToFile()` line 133, `loadFromFile()` line 175 | Default macro storage directory |

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L15-L189](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L15-L189)

### Cache Dependencies

The macro system updates cache state through `CacheManager.cache`:

| Cache Key | Updated By | Purpose |
| --- | --- | --- |
| `lastSaveDirectory` | `saveToFile()` line 153 | Remember last save location |
| `lastLoadDirectory` | `loadFromFile()` line 193 | Remember last load location |

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L153-L193](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L153-L193)

### Logging Integration

All macro operations produce log messages via `LogManager.log()`:

* Recording start/stop (lines 28, 33)
* Playback start/complete/abort (lines 41, 82, 84)
* Individual event recording (via `GlobalMouseListener`)
* File save/load success/failure (lines 164, 166, 250, 252)

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L14-L252](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L14-L252), [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L18-L125](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L18-L125)

---

## Component Interaction Map

```mermaid
flowchart TD

MacroManager["MacroManager"]
ConfigManager["ConfigManager"]
CacheManager["CacheManager"]
LogManager["LogManager"]
GlobalMouseListener["GlobalMouseListener"]
MouseAction["MouseAction<br>(referenced in 4.3)"]
ScreenUtil["ScreenUtil"]
OtherUtil["OtherUtil"]
MainFrame["MainFrame"]
HotkeyDialog["HotkeyDialog"]
JNativeHook["com.github.kwhat.jnativehook"]
Robot["java.awt.Robot"]
MMCFiles["*.mmc files"]
ConfigFile["config.cfg"]
CacheFile["cache.json"]

JNativeHook --> GlobalMouseListener
GlobalMouseListener --> MacroManager
GlobalMouseListener --> ScreenUtil
GlobalMouseListener --> OtherUtil
GlobalMouseListener --> HotkeyDialog
MacroManager --> MouseAction
MouseAction --> Robot
MainFrame --> MacroManager
ConfigManager --> ConfigFile
CacheManager --> CacheFile
MacroManager --> MMCFiles

subgraph subGraph6 ["File System"]
    MMCFiles
    ConfigFile
    CacheFile
end

subgraph subGraph5 ["External Libraries"]
    JNativeHook
    Robot
end

subgraph src/io/github/.../ui/frame/ ["src/io/github/.../ui/frame/"]
    MainFrame
    HotkeyDialog
end

subgraph src/io/github/.../util/ ["src/io/github/.../util/"]
    ScreenUtil
    OtherUtil
end

subgraph src/io/github/.../action/ ["src/io/github/.../action/"]
    MouseAction
end

subgraph src/io/github/.../listener/ ["src/io/github/.../listener/"]
    GlobalMouseListener
end

subgraph src/io/github/.../manager/ ["src/io/github/.../manager/"]
    MacroManager
    ConfigManager
    CacheManager
    LogManager
    MacroManager --> ConfigManager
    MacroManager --> CacheManager
    MacroManager --> LogManager
end
```

**Sources:** [src/io/github/samera2022/mouse_macros/manager/MacroManager.java L1-L256](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/manager/MacroManager.java#L1-L256), [src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java L1-L194](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/listener/GlobalMouseListener.java#L1-L194)