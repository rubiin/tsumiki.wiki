
Welcome to the HyDePanel wiki!
# System Configuration

This repository defines the configuration settings for a modular system, allowing users to customize the layout, icons, intervals, and various components. The configuration is written in Python and structured using typed dictionaries for strong typing.

## Default Configuration

The default configuration is stored in the `DEFAULT_CONFIG` dictionary. It includes default values for various sections, such as the layout of the bar, settings for battery, CPU, weather, and other system components.

## Layout Configuration

The layout configuration defines the sections of the bar and the components displayed in each section:

```json
"layout": {
    "left_section": ["workspaces", "window_title"],
    "middle_section": ["datetime"],
    "right_section": [
        "weather",
        "updates",
        "battery",
        "bluetooth",
        "system_tray",
        "power",
    ],
}
```

* left_section: Displays workspace and window title.
* middle_section: Displays datetime.
* right_section: Displays weather, updates, battery, bluetooth, system tray, and power.


# Component Configurations
Each component, such as hypr_sunset, battery, cpu, memory, etc., has its own configuration with customizable options. Here's an example for the battery component:

```json
"hypr_sunset": {
    "temperature": "2800k",
    "enabled_icon": "󱩌",
    "disabled_icon": "󰛨",
    "icon_size": "12px",
    "interval": 2000,
    "enable_label": true,
    "enable_tooltip": true
}
```
Other components follow a similar structure, where each configuration defines things like icon_size, enable_label, and enable_tooltip.

## Battery 
```json
"battery": {
    "enable_label": true,
    "enable_tooltip": true,
    "hide_label_when_full": true,
}
```
* hide_label_when_full: Hide battery level when battery is full.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip.

## Bluetooth 
```json
"bluetooth": {
    "icon_size": 22,
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon_size: Size of the icon in number.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## Brightness 
```json
"brightness": {
    "icon_size": "14px",
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon_size: Size of the icon in px.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## CPU 
```json
"cpu": {
    "icon": "",
    "icon_size": "12px",
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon: The icon used to display the module.
* icon_size: Size of the icon in px.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip.

## HyprIdle 
```json
"hypr_idle": {
    "enabled_icon": "",
    "disabled_icon": "",
    "icon_size": "12px",
    "interval": 2000,
    "enable_label": true,
    "enable_tooltip": true,
}
```
* enabled_icon: The icon used when enabled.
* disabled_icon: The icon used when disabled.
* icon_size: Size of the icon.
* interval: The update interval for hypridle.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip.

## HyprSunset 
```json
"hypr_sunset": {
    "temperature": "2800k",
    "enabled_icon": "󱩌",
    "disabled_icon": "󰛨",
    "icon_size": "12px",
    "interval": 2000,
    "enable_label": true,
    "enable_tooltip": true,
}
```
* temperature: Sets the color temperature.
* enabled_icon: The icon used when enabled.
* disabled_icon: The icon used when disabled.
* icon_size: Size of the icon.
* interval: The update interval for hyprsunset.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip.

## Language 
```json
"language": {"length": 3}

```
* length - Sets the length of the language display.

## Memory 
```json
"memory": {
    "icon": "",
    "icon_size": "12px",
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon: The icon used to display the module.
* icon_size: Size of the icon in px.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## MPRIS 
```json
"mpris": {
    "length": 30,
    "enable_tooltip": true,
}
```
Configures the media player information system (MPRIS) display settings.

## Power Button 
```json
"power": {"icon": "󰐥", "icon_size": "12px", "enable_tooltip": true}

```
* icon: The icon used to display the module.
* icon_size: Size of the icon in px.
* enable_tooltip: Whether to show a tooltip

## Recorder 
```json
"recorder": {  
    "photos": "Pictures/Screenshots",
    "videos": "Videos/Screencasting",
    "tooltip": true,
    "icon_size": 14
}

```
* photos: The icon used to display the module.
* videos: Size of the icon in px.
* tooltip: Whether to show a tooltip
* icon_size: Size of the icon in number


## Storage 
```json
"storage": {
    "icon": "󰋊",
    "icon_size": "14px",
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon: The icon used to display the module.
* icon_size: Size of the icon in px.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## TaskBar and System Tray 
```json
"task_bar": {"icon_size": 22}
"system_tray": {"icon_size": 22}
```
* size - the size of the icon in number

## Updates 
```json
"updates": {
    "os": "arch",
    "icon": "󱧘",
    "icon_size": "14px",
    "interval": 60000,
    "enable_tooltip": true,
    "enable_label": true,
}
```

* os: The os to fetch updates count for.
* icon: The icon used to display the module.
* icon_size: Size of the icon in px.
* interval: The update interval for update.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## Volume 
```json
"volume": {
    "icon_size": "14px",
    "enable_label": true,
    "enable_tooltip": true,
}
```
* icon_size: Size of the icon in px.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## Weather 
```json
"weather": {
    "location": "Kathmandu",
    "interval": 60000,
    "enable_tooltip": true,
    "enable_label": true,
}
```

* location: The location to display weather for.
* interval: The update interval for weather.
* enable_label: Whether to show a label.
* enable_tooltip: Whether to show a tooltip

## Window Title 
```json
"window_title": { 
    "truncation": true,
    "truncation_size": 50, 
    "enable_icon": true}

```
* truncation: whether to limit the window title.
* truncation_size: Maximum length for the window title (requires truncation set to true).
* enable_icon: Whether to display the icon in the title bar.

## Workspaces 
```json
"workspaces": {"count": 8,"hide_unoccupied": true,
    "reverse_scroll": false,
    "empty_scroll": false,
    "icon_map": {
      "1":"",
      "2": "",
      "3": "",
      "4": "󰏆",
      "5": "",
      "6": "󰕼",
      "7": "󰏦",
      "8": "󰏧"
    }, "ignore": [1] }
```
* count: Number of workspaces.
* hide_unoccupied: Indicates whether workspaces should show as occupied or not.
* reverse_scroll: Invert scroll direction
* empty_scroll: scroll to empty workspaces
* icon_map: map an icon to a workspace instead of number
* ignore: ignores workspaces from the widget
