# Overview: Custom FX and Instrument Mappings

CSI allows users to create custom FX and instrument mappings that work across one or more control surfaces. FX Zones function similarly to surface [[Zones|04-‐-Zones]], as both involve mapping Widgets defined in our surface.txt files to desired behaviors. However, the primary difference lies in the nature of those behaviors:  

- In a surface [[Zone|04-‐-Zones]], widgets are mapped to actions within Reaper itself.  
- In an FX Zone, widgets are mapped to parameters of an FX plugin (e.g., VST, VSTi, VST3, VST3i, AU, AUi, CLAP, JSFX, etc.).  

There are two main methods for creating FX Zones:  
1. Using CSI's **[[Learn|FX-Mapping:-Learn-Mode]]** feature.  
2. Manually creating and editing **fx.zon** files in a text editor. See [[FX Mapping: Manual|FX-Mapping:-Manual]]  

Each plugin requires its own unique `.zon` file, which should be placed inside your **CSI/[SurfaceName]/FXZones/** folder. A `.zon` file is a plain text file that you create and rename with the `.zon` extension. The file name can be anything you prefer, but as a best practice, you typically want include the plugin format, plugin name, and manufacturer name when creating your own FX Zones (CSI will do this for you when using the Learn feature).

More details on using the Learn feature and activating FX Zones are provided in their respective sections.
