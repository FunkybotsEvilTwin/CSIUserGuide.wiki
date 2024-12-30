# Overview: Custom FX and Instrument Mappings

CSI allows users to create custom FX and instrument mappings that work across one or more control surfaces. FX Zones function similarly to surface [[Zones|04-‐-Zones]], as both involve mapping Widgets defined in our surface.txt files to desired behaviors. However, the primary difference lies in the nature of those behaviors:  

- In a surface [[Zone|04-‐-Zones]], widgets are mapped to actions within Reaper itself.  
- In an FX Zone, widgets are mapped to parameters of an FX plugin (e.g., VST, VSTi, VST3, VST3i, AU, AUi, CLAP, JSFX, etc.).  

There are two main methods for creating FX Zones:  
1. Using CSI's **[[Learn|FX-Mapping:-Learn-Mode]]** feature.  
2. Manually creating and editing **fx.zon** files in a text editor. See [[FX Mapping: Manual|FX-Mapping:-Manual]]  

Each plugin requires its own unique `.zon` file, which should be placed inside your **CSI/[SurfaceName]/FXZones/** folder. A `.zon` file is a plain text file that you create and rename with the `.zon` extension. The file name can be anything you prefer, but as a best practice, you typically want include the plugin format, plugin name, and manufacturer name when creating your own FX Zones (CSI will do this for you when using the Learn feature).

More details on using the Learn feature and activating FX Zones are provided in their respective sections.

### An Example of an FX Zone

Let’s begin by reviewing a simple `fx.zon` file and breaking it down into its component parts, then working backwards to explain how we got there. In this example, I’m using the UAD Teletronix LA-2A Silver plugin, mapped to the widgets on an MCU/X-Touch Universal-style device. This example may look complex at first, but it’s straightforward when examined line by line.

```
Zone "VST: UAD Teletronix LA-2A Silver (Universal Audio, Inc.)" "LA2ASlv"
     Rotary1             FXParam 0 
     RotaryPush1         NoAction
     DisplayUpper1       FixedTextDisplay "Thresh"
     DisplayLower1       FXParamValueDisplay 0

     Rotary2             FXParam 3
     RotaryPush2         NoAction  
     DisplayUpper2       FixedTextDisplay "HF Emph"
     DisplayLower2       FXParamValueDisplay 3

     Rotary3             FXParam 1
     RotaryPush3         NoAction 
     DisplayUpper3       FixedTextDisplay "Output" 
     DisplayLower3       FXParamValueDisplay 1 

     Rotary4             NoAction
     RotaryPush4         FXParam 2 [ 0.0 1.0 ]
     DisplayUpper4       FixedTextDisplay "CompLim" 
     DisplayLower4       FXParamValueDisplay 2

     Rotary5             FXParam 4 [ 0.0 0.50 1.0 ]
     RotaryPush5         NoAction     
     DisplayUpper5       FixedTextDisplay "Meter" 
     DisplayLower5       FXParamValueDisplay 4

     Rotary6             NoAction
     RotaryPush6         NoAction     
     DisplayUpper6       NoAction
     DisplayLower6       NoAction

     Rotary7             NoAction 
     RotaryPush7         NoAction
     DisplayUpper7       NoAction 
     DisplayLower7       NoAction 

     Rotary8             FXParam 8
     RotaryPush8         ToggleFXBypass
     DisplayUpper8       FixedTextDisplay "Wet"
     DisplayLower8       FXBypassedDisplay
ZoneEnd

```


### Open Up a Plain Text Editor

As mentioned earlier, `fx.zon` files are plain text files, so to create one, start by opening a text editor application.  
**Tip:** If your `fx.zon` file isn’t being read by CSI, ensure you’re not using rich text or any special encoding features in your text editor.

To enhance readability and troubleshooting, align FX parameters and actions using spaces, as shown in the example. Notice how the CSI actions are horizontally aligned? While this requires extra effort during zone creation, it minimizes errors later. It’s recommended to use the spacebar instead of the Tab key, as tab alignment may vary between applications.

### The First and Last Lines of an FX Zone (Plugin Type, Plugin Name, Plugin Alias)

The first line of an FX zone file must include the plugin name exactly as it appears in Reaper. You can optionally add a plugin alias (short name) for clarity in FX lists.

In the example above, the first line is:

```
Zone "VST: UAD Teletronix LA-2A Silver (Universal Audio, Inc.)" "LA2ASlv"
```

- **`Zone`**: Required keyword.  
- **Plugin Name**: This must match the name exactly as it appears in Reaper, including the plugin format (e.g., VST, VST3). Any typo will prevent the mapping from working. If you use multiple versions of a plugin (e.g. VST2, VST3, and CLAP), you would need to create a separate `.zon` file for type you use.  
**Tip:** FXParams may differ between plugin formats, so renaming and reusing files may not always work.

- **Alias**: The second string, `"LA2ASlv"`, is an alias (or short name). While optional, it’s recommended to create a concise alias for better clarity on your control surface. Without an alias, you may see something generic like `VST: UAD`, which doesn’t specify the plugin.

The last line of the file is:
```
ZoneEnd
```
This is required to close the FX zone definition. Every CSI zone file, FX or otherwise, must end with this keyword.
