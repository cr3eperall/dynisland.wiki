# Configuration

## Config structure with defaults

```ron
Config(
  loaded_modules: ["all"],
  layout: "SimpleLayout",
  general_style_config: (
    minimal_height: 40, // minimum height for the activities, this is the forced height for minimal and compact mode
    minimal_width: 60, // minimum width for the activities, this is the forced width for the minimal mode
    blur_radius: 6.0, // the final blur radius when an activity transitions to another mode
    enable_drag_stretch: false, // whether to enable stretching the widgets by dragging 
  ),
  layout_configs: {
    "SimpleLayout": (
      orientation_horizontal: true,
      window_position: (
        layer: ("Top"),
        h_anchor: ("Center"),
        v_anchor: ("Start"),
        margin_x: 0,
        margin_y: 0,
        exclusive_zone: -1,
        monitor: "",
        layer_shell: true,
      ),
      auto_minimize_timeout: 5000,
    ),
  },
  module_config: {},
  debug: None,
)
```