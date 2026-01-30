# About and Update Information Dialogs

> **Relevant source files**
> * [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java)
> * [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java)

## Purpose and Scope

This document covers the **AboutDialog** and **UpdateInfoDialog** classes, which provide informational displays to the user. The `AboutDialog` presents author information and repository links, while the `UpdateInfoDialog` displays version history and changelog entries. Both dialogs are accessed through the Settings menu and share common patterns for theming, localization, and window management.

For information about the UpdateInfo enum that provides version data, see [Version History and Updates](Version-History-and-Updates). For details about the general settings interface that launches these dialogs, see [Settings Dialog](Settings-Dialog).

---

## Dialog Class Overview

Both dialogs extend `JDialog` and follow similar architectural patterns. The following diagram shows their relationship to the broader UI system:

```mermaid
flowchart TD

SettingsDialog["SettingsDialog"]
AboutDialog["AboutDialog"]
UpdateInfoDialog["UpdateInfoDialog"]
JDialog["javax.swing.JDialog"]
UpdateInfo["UpdateInfo enum"]
OtherConsts["OtherConsts"]
Localizer["Localizer"]
ComponentUtil["ComponentUtil"]
ConfigManager["ConfigManager"]
CacheManager["CacheManager"]
WindowClosingAdapter["WindowClosingAdapter"]
Desktop["java.awt.Desktop"]

SettingsDialog --> AboutDialog
SettingsDialog --> UpdateInfoDialog
AboutDialog --> JDialog
UpdateInfoDialog --> JDialog
AboutDialog --> OtherConsts
AboutDialog --> Desktop
UpdateInfoDialog --> UpdateInfo
AboutDialog --> ComponentUtil
UpdateInfoDialog --> ComponentUtil
AboutDialog --> Localizer
UpdateInfoDialog --> Localizer
AboutDialog --> ConfigManager
UpdateInfoDialog --> ConfigManager
AboutDialog --> CacheManager
UpdateInfoDialog --> CacheManager
AboutDialog --> WindowClosingAdapter
UpdateInfoDialog --> WindowClosingAdapter
```

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L1-L69](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L1-L69), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L1-L135](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L1-L135)

---

## AboutDialog

### Purpose and Access

The `AboutDialog` displays author information and provides a link to the project's GitHub repository. It is launched from the Settings Dialog when the user clicks the "About Author" button.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L14-L69](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L14-L69)

### UI Structure

The dialog consists of three main sections arranged vertically:

```mermaid
flowchart TD

AboutDialog["AboutDialog (JDialog)"]
ContentPanel["content (JPanel)<br>BoxLayout.Y_AXIS"]
AboutTitle["aboutTitle (JLabel)<br>Bold 18pt"]
Separator1["JSeparator"]
AboutArea["aboutArea (JTextArea)<br>350x200px<br>Non-editable, wrapped"]
BottomPanel["bottomPanel (JPanel)<br>FlowLayout.CENTER"]
GitHubButton["githubButton (JButton)<br>Hand cursor"]

AboutDialog --> ContentPanel
AboutDialog --> BottomPanel

subgraph BorderLayout.SOUTH ["BorderLayout.SOUTH"]
    BottomPanel
    GitHubButton
    BottomPanel --> GitHubButton
end

subgraph BorderLayout.CENTER ["BorderLayout.CENTER"]
    ContentPanel
    AboutTitle
    Separator1
    AboutArea
    ContentPanel --> AboutTitle
    ContentPanel --> Separator1
    ContentPanel --> AboutArea
end
```

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L20-L59](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L20-L59)

### Component Breakdown

| Component | Type | Properties | Purpose |
| --- | --- | --- | --- |
| `aboutTitle` | `JLabel` | Bold, 18pt font | Displays localized "About Author" heading |
| `aboutArea` | `JTextArea` | 350×200px, non-editable, line wrap enabled | Displays author information from `OtherConsts.ABOUT_AUTHOR` |
| `githubButton` | `JButton` | Hand cursor | Opens GitHub repository URL in default browser |

The `aboutArea` component loads its text content from [OtherConsts.ABOUT_AUTHOR L32](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/OtherConsts.ABOUT_AUTHOR#L32-L32)

 and is configured with the following properties:

* `setEditable(false)` - Prevents user editing
* `setLineWrap(true)` and `setWrapStyleWord(true)` - Enables word wrapping
* `setOpaque(false)` and `setBorder(null)` - Removes visual chrome for seamless theming

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L25-L41](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L25-L41)

### GitHub Integration

The GitHub button uses `java.awt.Desktop` to launch the system's default browser:

```mermaid
sequenceDiagram
  participant User
  participant GitHubButton
  participant Desktop
  participant Browser

  User->>GitHubButton: "Click"
  GitHubButton->>Desktop: "browse(URI)"
  Desktop->>Browser: "Open URL"
  loop [Exception occurs]
    Desktop-->>GitHubButton: "Exception"
    GitHubButton->>User: "JOptionPane error dialog"
  end
```

If the browser cannot be opened (e.g., unsupported platform or security restrictions), an error dialog is displayed using localized text from <FileRef file-url="[https L53](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/Localizer.get(%5C%22settings.about_author.browser_opening_failed%5C%22)#L53-L53)" min=53  file-path="Localizer.get("settings.about_author.browser_opening_failed")">Hii

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L49-L55](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L49-L55)

### Window Management

The `AboutDialog` uses the **cache-based sizing strategy**:

* <FileRef file-url="[https L17](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/setName(%5C%22settings.about_author%5C%22)#L17-L17)" min=17  file-path="setName("settings.about_author")">Hii - Registers the dialog with `CacheManager` for size persistence
* [ComponentUtil.adjustFrameWithCache L61-L65](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/ComponentUtil.adjustFrameWithCache()#L61-L65)  - Calculates optimal size and restores cached dimensions if available
* The sizing algorithm considers three component groups: titles, text areas, and bottom panels

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L17-L65](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L17-L65)

---

## UpdateInfoDialog

### Purpose and Access

The `UpdateInfoDialog` displays version history and changelog information. Users can select different versions from a dropdown to view their respective release notes. It is launched from the Settings Dialog when the user clicks the "Update Information" button.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L16-L83](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L16-L83)

### UI Structure

```mermaid
flowchart TD

UpdateInfoDialog["UpdateInfoDialog (JDialog)"]
ContentPanel["content (JPanel)<br>BoxLayout.Y_AXIS<br>30px padding"]
UpdateTitle["updateInfoTitle (JLabel)<br>Bold 18pt"]
Separator["JSeparator"]
ComboPanel["comboPanel (JPanel)<br>BoxLayout.X_AXIS"]
UpdateArea["updateInfoArea (JTextArea)<br>Non-editable, wrapped"]
SelectLabel["selectLabel (JLabel)"]
InfoCombo["infoCombo (JComboBox)"]
UpdateInfoEnum["UpdateInfo.values()"]

UpdateInfoDialog --> ContentPanel
ComboPanel --> SelectLabel
ComboPanel --> InfoCombo
InfoCombo --> UpdateInfoEnum
InfoCombo --> UpdateArea

subgraph subGraph1 ["ComboPanel Components"]
    SelectLabel
    InfoCombo
end

subgraph BorderLayout.CENTER ["BorderLayout.CENTER"]
    ContentPanel
    UpdateTitle
    Separator
    ComboPanel
    UpdateArea
    ContentPanel --> UpdateTitle
    ContentPanel --> Separator
    ContentPanel --> ComboPanel
    ContentPanel --> UpdateArea
end
```

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L21-L75](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L21-L75)

### Version Selection Mechanism

The version dropdown (`infoCombo`) is populated from the `UpdateInfo` enum:

| Initialization Step | Code Reference | Description |
| --- | --- | --- |
| Get version names | [UpdateInfo.getAllDisplayNames L122](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/UpdateInfo.getAllDisplayNames()#L122-L122) | Retrieves display names for all versions |
| Calculate optimal width | [lines 124-130](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 124-130) | Measures text width using `FontMetrics` to prevent truncation |
| Set initial selection | [infoCombo.setSelectedIndex L50](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/infoCombo.setSelectedIndex(length - 1)#L50-L50) | Selects the most recent version (last in enum) |
| Load initial content | UpdateInfo.values()[length - 1].getFormattedLog():57 | Displays changelog for selected version |

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L48-L58](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L48-L58), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L121-L134](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L121-L134)

### Dynamic Content Loading

When the user selects a different version, the content updates dynamically:

```mermaid
sequenceDiagram
  participant User
  participant InfoCombo
  participant ActionListener
  participant UpdateInfoArea
  participant UpdateInfoDialog
  participant UpdateInfo

  User->>InfoCombo: "Select version"
  InfoCombo->>ActionListener: "actionPerformed()"
  ActionListener->>ActionListener: "Get selected index"
  ActionListener->>UpdateInfo: "values()[idx].getFormattedLog()"
  UpdateInfo-->>ActionListener: "Formatted changelog"
  ActionListener->>UpdateInfoArea: "setText()"
  ActionListener->>UpdateInfoDialog: "applyOptimalSize()"
  UpdateInfoDialog->>UpdateInfoDialog: "Calculate new dimensions"
  UpdateInfoDialog->>UpdateInfoDialog: "setSize() + revalidate() + repaint()"
```

The action listener is defined at [lines 67-73](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 67-73)

 and performs the following operations:

1. Retrieves the selected index from the combo box
2. Validates the index is within bounds
3. Fetches the formatted log from the corresponding `UpdateInfo` enum value
4. Updates the text area content
5. Recalculates optimal window dimensions

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L67-L73](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L67-L73)

### Optimal Sizing Algorithm

Unlike `AboutDialog`, `UpdateInfoDialog` does **not** use the cache-based sizing strategy ([comment line 23](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/comment line 23)

), instead implementing a custom optimal sizing algorithm:

```mermaid
flowchart TD

Start["applyOptimalSize()"]
CalcChrome["Calculate chrome height:<br>Insets + all non-text components"]
TestMeasure["Test measurement:<br>Set width=500px<br>Get text height at 500px"]
CalcArea["Calculate text area 'product':<br>textAreaApprox = 500 × textHeight"]
QuadFormula["Solve quadratic equation:<br>A=1.0<br>B=-1.5×chromeHeight<br>C=-1.5×textAreaApprox<br>w = (-B + √(B²-4AC)) / 2A"]
ApplyMin["Apply minimum width:<br>max(optimalWidth, 400)"]
Redundancy1["Add redundancy:<br>width += 30px"]
RecalcHeight["Recalculate text height<br>at final width"]
Redundancy2["Add redundancy:<br>height += 45px"]
SetSize["setSize(width, height)<br>revalidate() + repaint()"]

Start --> CalcChrome
CalcChrome --> TestMeasure
TestMeasure --> CalcArea
CalcArea --> QuadFormula
QuadFormula --> ApplyMin
ApplyMin --> Redundancy1
Redundancy1 --> RecalcHeight
RecalcHeight --> Redundancy2
Redundancy2 --> SetSize
```

#### Algorithm Details

The optimal sizing algorithm at [lines 85-113](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 85-113)

 uses a quadratic equation to balance window width against text height, ensuring the content fits without excessive scrolling:

**Step 1: Chrome Height Calculation** [lines 86-91](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 86-91)

```
chromeHeight = content.getInsets() + Σ(non-text component heights)
```

**Step 2: Text Area Approximation** [lines 93-95](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 93-95)

* Uses a test width of 500px
* Measures text height using `javax.swing.text.View`
* Calculates approximation: `textAreaApprox = 500 × textHeight`

**Step 3: Quadratic Solution** [lines 97-101](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 97-101)

The algorithm seeks a width `w` where the aspect ratio (width/height) is approximately 1.5:1:

```
w / (chromeHeight + textHeight) ≈ 1.5
```

Since `textHeight` varies inversely with width (due to text wrapping), this becomes:

```
w / (chromeHeight + textAreaApprox/w) = 1.5
```

Rearranging into standard form:

```
A·w² + B·w + C = 0
where A = 1.0, B = -1.5×chromeHeight, C = -1.5×textAreaApprox
```

**Step 4: Constraints and Redundancy** [lines 103-110](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 103-110)

* Minimum width: 400px
* Width redundancy: +30px to prevent wrapping edge cases ([comment line 105](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/comment line 105) )
* Height redundancy: +45px for title bar and padding ([comment line 110](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/comment line 110) )

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L85-L113](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L85-L113)

### Text Height Measurement

The `getTextAreaHeightAtWidth()` helper method at [lines 115-119](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/lines 115-119)

 uses Swing's internal text rendering engine:

```mermaid
flowchart TD

TextArea["JTextArea"]
UI["ComponentUI"]
RootView["View (root)"]
Height["Calculated Height"]

TextArea --> UI
UI --> RootView
RootView --> Height
```

This approach accurately measures how much vertical space the text will require at a given width, accounting for line wrapping behavior.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L115-L119](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L115-L119)

---

## Common Dialog Features

### Modal Behavior

Both dialogs are configured as modal windows:

* [setModal(true)](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/setModal(true))  blocks interaction with parent windows until closed
* User must close the dialog before returning to the Settings Dialog

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L19](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L19-L19), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L25](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L25-L25)

### Window Management

| Feature | AboutDialog | UpdateInfoDialog |
| --- | --- | --- |
| Caching | Uses cache ([setName L17](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/setName#L17-L17) <br> ) | Does not use cache ([comment L23](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/comment#L23-L23) <br> ) |
| Sizing Strategy | `ComponentUtil.adjustFrameWithCache()` | Custom `applyOptimalSize()` |
| Positioning | Centered relative to parent | Centered on screen (`setLocationRelativeTo(null)`) |
| Window Listener | `WindowClosingAdapter` | `WindowClosingAdapter` |

The `WindowClosingAdapter` is registered on both dialogs to handle window closing events consistently with the application's window management strategy.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L17-L67](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L17-L67), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L23-L82](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L23-L82)

### Localization Integration

Both dialogs fetch all user-visible strings from the `Localizer`:

| String Key | Usage | Dialog |
| --- | --- | --- |
| `"settings.about_author"` | Title and heading | AboutDialog |
| `"settings.about_author.browser_opening_failed"` | Error message | AboutDialog |
| `"settings.update_info"` | Title and heading | UpdateInfoDialog |
| `"settings.update_info.select_version"` | Dropdown label | UpdateInfoDialog |

This ensures all text respects the user's language preference configured in settings.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L16-L53](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L16-L53), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L22-L43](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L22-L43)

### Theme Application

Both dialogs apply the current theme (dark or light mode) via `ComponentUtil`:

```mermaid
flowchart TD

ConfigManager["ConfigManager.config"]
EnableDarkMode["config.enableDarkMode"]
Mode["Mode?"]
DarkMode["OtherConsts.DARK_MODE"]
LightMode["OtherConsts.LIGHT_MODE"]
ComponentUtil["ComponentUtil.setMode()"]
ContentPane["Dialog ContentPane"]
AllComponents["All child components"]

ConfigManager --> EnableDarkMode
EnableDarkMode --> Mode
Mode --> DarkMode
Mode --> LightMode
DarkMode --> ComponentUtil
LightMode --> ComponentUtil
ComponentUtil --> ContentPane
ContentPane --> AllComponents
```

The theme is applied at [AboutDialog L60](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/AboutDialog#L60-L60)

 and [UpdateInfoDialog L77](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/UpdateInfoDialog#L77-L77)

 using:

```
ComponentUtil.setMode(getContentPane(), 
    config.enableDarkMode ? OtherConsts.DARK_MODE : OtherConsts.LIGHT_MODE);
```

This recursively applies the color scheme defined in `ColorConsts` to all components in the dialog.

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L60](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L60-L60), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L77](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L77-L77)

---

## Integration with Settings System

The following sequence shows how these dialogs are launched from the Settings Dialog:

```mermaid
sequenceDiagram
  participant User
  participant SettingsDialog
  participant AboutDialog
  participant UpdateInfoDialog
  participant UpdateInfo
  participant OtherConsts

  note over User,OtherConsts: About Dialog Flow
  User->>SettingsDialog: "Click 'About Author' button"
  SettingsDialog->>AboutDialog: "new AboutDialog()"
  AboutDialog->>OtherConsts: "Load ABOUT_AUTHOR text"
  AboutDialog->>AboutDialog: "Apply theme, adjust size"
  AboutDialog->>User: "Display modal dialog"
  User->>AboutDialog: "Close dialog"
  note over User,OtherConsts: Update Info Dialog Flow
  User->>SettingsDialog: "Click 'Update Information' button"
  SettingsDialog->>UpdateInfoDialog: "new UpdateInfoDialog()"
  UpdateInfoDialog->>UpdateInfo: "getAllDisplayNames()"
  UpdateInfo-->>UpdateInfoDialog: "Version list"
  UpdateInfoDialog->>UpdateInfo: "getFormattedLog() for latest"
  UpdateInfo-->>UpdateInfoDialog: "Changelog text"
  UpdateInfoDialog->>UpdateInfoDialog: "applyOptimalSize()"
  UpdateInfoDialog->>User: "Display modal dialog"
  User->>UpdateInfoDialog: "Select different version"
  UpdateInfoDialog->>UpdateInfo: "getFormattedLog() for selected"
  UpdateInfo-->>UpdateInfoDialog: "Changelog text"
  UpdateInfoDialog->>UpdateInfoDialog: "applyOptimalSize()"
  User->>UpdateInfoDialog: "Close dialog"
```

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java L15-L68](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java#L15-L68), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java L21-L83](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java#L21-L83)

---

## Summary Table

| Aspect | AboutDialog | UpdateInfoDialog |
| --- | --- | --- |
| **Primary Purpose** | Display author information and GitHub link | Display version history and changelog |
| **Data Source** | `OtherConsts.ABOUT_AUTHOR` | `UpdateInfo` enum |
| **Interactive Elements** | GitHub button (opens browser) | Version dropdown (switches content) |
| **Sizing Strategy** | Cache-based via `ComponentUtil` | Custom quadratic algorithm |
| **Uses Cache** | Yes (`setName` set) | No (explicit comment) |
| **Content Update** | Static (loaded once) | Dynamic (changes with dropdown) |
| **File References** | [AboutDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/AboutDialog.java) | [UpdateInfoDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/UpdateInfoDialog.java) |

**Sources:** [src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/AboutDialog.java), [src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java](https://github.com/Samera2022/MouseMacros/blob/1eb6620b/src/io/github/samera2022/mouse_macros/ui/frame/settings/UpdateInfoDialog.java)