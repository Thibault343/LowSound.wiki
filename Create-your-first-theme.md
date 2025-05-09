# Create your first theme
## Step by step
1. Create a json file
2. You have to complete with the colors wanted. exemple: 
```json
{
  "color_scheme": {
    "primary": "#2196F3",              // Main color (e.g. buttons, primary accents)
    "primary_container": "#BBDEFB",    // Lighter version of the primary color (e.g. card backgrounds)
    "secondary": "#4CAF50",            // Secondary color (e.g. toggles, sliders, chips)
    "secondary_container": "#C8E6C9",  // Lighter version of the secondary color
    "background": "#213448",           // Main background of the entire app
    "surface": "#FFFFFF",              // Background for surfaces (cards, sheets, dialogs)
    "error": "#FF0000",                // Color used for error elements (e.g. error messages)

    "on_primary": "#FFFFFF",           // Text/icon color displayed on top of `primary`
    "on_secondary": "#000000",         // Text/icon color on top of `secondary`
    "on_surface": "#FFFFFF",           // Text/icon color on surface backgrounds
    "on_background": "#FFFFFF",        // Text/icon color on the main background
    "on_error": "#FFFFFF"              // Text/icon color on top of error backgrounds
  },

  "page_bgcolor": "#213448",           // Background color of the page itself (can override `background`)
  "theme_mode": "dark"                 // Theme mode: "light" or "dark"
}
```
3. import in the theme folder 
[default.json](https://github.com/user-attachments/files/20118336/default.json)
