WIP

# Learn Mode
Learn Mode is an easy-to-use way to map FX and instruments and works like many MIDI learn systems in plugins. Basically, you move a control on the plugin, move a control on your surface, and press Link to establish the connection. The high-level process is:

1. Focus the FX in Reaper
2. Activate Learn Mode (run the `LearnFocusedFX` action on your surface) - the Learn window pops up

![CSI Learn Mode Window screen print](https://i.imgur.com/PskLcpt.png)

3. Move a control on the surface
4. Move an FXParam in Reaper with your mouse
5. Press the Link button

![CSI Learn Mode Link Button screen print](https://i.imgur.com/TTVJ5lU.png)

6. Repeat steps 2 thru 5 as needed for additional parameters
7. Once complete, press Save

That's literally it! You should now be able to go in and activate and use your newly created fx.zon like any other. 

If you'd like to cancel at any point and start over without saving, simply close the Learn window.

If want to edit the Plugin name, as it will appear on your surface, click the Alias button.

![CSI Learn Mode Alias Button screen print](https://i.imgur.com/mOvsDJi.png)

Once you've established a link between a Widget and a FXParam, the `Edit` button becomes active. You can use the Edit button to modify the parameter alias, the number of steps (if a stepped parameter), ring style, and other features.

![CSI Learn Mode Edit window](https://i.imgur.com/hFYcxRh.png)

# How to Setup/Create Zone Files for Auto-Mapping and Learn
Auto-mapping and Learn require some zone files setup to provide CSI instructions as to how your surface behaves and how you'd like the mappings to work by default. CSI Support Files for the included surfaces should include the appropriate zone files already, however, if you're setting up a different surface or want to edit the mappings/behavior, you should keep reading.

## SurfaceFXLayout Zone
A SurfaceFXLayout.zon file is the first requirement for auto-mapping and Learn mode. This zone type dictates the available widgets for FX mapping, the default widget for automapping (whether a fader or a rotary), which displays they will be assigned to, and more.

Let's begin with a typical SurfaceFXLayout for an MCU-style device with Rotary, Rotary Push, and Fader widgets along with 2 displays. If you want auto-mapping to put the FXParams on the Rotary encoders by default, your SurfaceFXLayout.zon would look like this (notice we're defining the default RingStyle as dot in the Rotary line): 
```
Zone SurfaceFXLayout
    Rotary FXParam RingStyle=Dot
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Rotary RotaryPush Fader
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

If you wanted to put the FX parameters on the fader by default, we'd make changes to the default mapping in the SurfaceFXLayout.zon as shown below (notice we also changed the order in the #WidgetTypes line): 
```
Zone SurfaceFXLayout
    Fader FXParam
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Fader RotaryPush Rotary
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

Let's say you didn't want to use RotaryPush as your buttons in FX zones, you wanted to use the Select buttons instead, that would look like this...
```
Zone SurfaceFXLayout
    Fader FXParam
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Fader Select Rotary
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

## FXWidgetLayout Zone
The next requirement is an `FXWidgetLayout.zon`. 

This provides a second set of instructions to CSI about which modifier mappings to allow (if any), how many cell-rows the surface has (example: the Mackie C4 has 4 rows: A, B, C, D), and how many channels.

In the FXWidgetLayout examples shown below, the first set of quotes in each line represents the modifiers you want to use in the zone files (first block has empty quotes to represent: unmodified). The second set of quotes in each line represents the rows (if any). The number represents the number of channels/cells (all the examples below use 8 channel surfaces as they are the most common, but in a FaderPort16, the number would be 16).

Here is what an FXWidgetLayout zone for an MCU-style surface would look like. This file uses Shift, Option, Control, Alt, Shift+Option, Shift+Control, Shift+Alt modifier combinations. Other modifier combinations would not work unless added to this zone. You can add as many combination as you'd like.
```
Zone FXWidgetLayout
	Fader FXParam
	DisplayUpper FixedTextDisplay
	DisplayLower FXParamValueDisplay
ZoneEnd

#WidgetType Fader
#WidgetType RotaryPush
#WidgetType Rotary
#DisplayRow DisplayUpper
#DisplayRow DisplayLower
#RingStyle Dot
#RingStyle Fill
#RingStyle BoostCut
#RingStyle Spread
#SupportsColor
```

## Entering Learn Mode (LearnFocusedFX)
**LearnFocusedFX** is the CSI action needed to activate the Learn mode.
```
Zone Home
 
    Track    LearnFocusedFX

ZoneEnd
```
