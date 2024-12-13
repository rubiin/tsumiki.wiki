Welcome to the HyDePanel wiki!
# System Configuration

This repository defines the configuration settings for a modular system, allowing users to customize the layout, icons, intervals, and various components. The configuration is written in Python and structured using typed dictionaries for strong typing.

## Default Configuration

The default configuration is stored in the `DEFAULT_CONFIG` dictionary. It includes default values for various sections, such as the layout of the bar, settings for battery, CPU, weather, and other system components.

### Layout Configuration

The layout configuration defines the sections of the bar and the components displayed in each section:

```python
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
