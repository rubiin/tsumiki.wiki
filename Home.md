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




# Component Configurations
Each component, such as hypr_sunset, battery, cpu, memory, etc., has its own configuration with customizable options. Here's an example for the battery component:

```
python
Copy code
"battery": {
    "enable_label": True,
    "enable_tooltip": True,
    "interval": 2000,
    "hide_label_when_full": True,
}
```
Other components follow a similar structure, where each configuration defines things like icon_size, interval, enable_label, and enable_tooltip.

Example Configurations:
## HyprSunset:

python
Copy code
"hypr_sunset": {
    "temperature": "2800k",
    "enabled_icon": "󱩌",
    "disabled_icon": "󰛨",
    "icon_size": "12px",
    "interval": 2000,
    "enable_label": True,
    "enable_tooltip": True,
}

## Weather:

```
python
"weather": {
    "location": "Kathmandu",
    "interval": high_poll_interval,
    "enable_tooltip": True,
    "enable_label": True,
}
```

Component Descriptions
* Battery: Configure how battery status is displayed.
* CPU: Customize CPU display settings.
* Memory: Configure how memory usage is displayed.
* Workspaces: Number of workspaces and whether they are occupied.
* WindowTitle: Customize the window title display.
* Updates: Display system update information.
