# Widget Properties
Widget Properties are designed to send additional, specific, instructions to a given widget and added after the action in a zone file. For instance, on a typical MCU-style device, you can set the Rotary encoder feedback to vary between Dot, BoostCut, Fill, and Spread modes. Or turning off feedback for a given action.

 * [[Feedback|Widget Properties#feedback]]
 * [[RingStyle|Widget Properties#ringstyle]]
 * [[BarStyle|Widget Properties#barstyle]] 
 * [[BarStyle|Widget Properties#barstyle]]
 * [[Faderport Display Mode|Widget Properties#faderport_display_mode]]
 * [[Faderport Text Align|Widget Properties#text_align]]
 * [[SCE24 Off Color|Widget Properties#sce24_off_color]]
 * [[SCE24 On Color|Widget Properties#sce24_on_color]]
 * [[SCE24 DisplayText|Widget Properties#sce24_displaytext]]
 * [[SCE24 TopMargin|Widget Properties#sce24_topmargin]]
 * [[SCE24 BottomMargin|Widget Properties#sce24_bottommargin]]
 * [[SCE24 Font|Widget Properties#sce24_font]]
 * [[SCE24 TextColorOff|Widget Properties#sce24_textcoloroff]]
 * [[SCE24 TextColorOn|Widget Properties#sce24_textcoloron]]
 * [[SCE24 BackgroundColorOff|Widget Properties#sce24_backgroundcoloroff]]
 * [[SCE24 BackgroundColorOn|Widget Properties#sce24_backgroundcoloron]]
 * [[SCE24 RingStyle|Widget Properties#sce24_ringstyle]]
 * [[SCE24 LEDRingColor|Widget Properties#sce24_ledringcolor]]
 * [[SCE24 LEDRingColors|Widget Properties#sce24_ledringcolors]]
 * [[SCE24 Push|Widget Properties#sce24_push]]
 * [[SCE24 PushColor|Widget Properties#sce24_pushcolor]]
 * [[SCE24 TopMargin|Widget Properties#sce24_topmargin]]
 * [[SCE24 BottomMargin|Widget Properties#sce24_bottommargin]]
 * [[SCE24 Font|Widget Properties#sce24_font]]
 * [[SCE24 TextColor|Widget Properties#sce24_textcolor]]
 * [[SCE24 BackgroundColor|Widget Properties#sce24_backgroundcolor]]


## Feedback
CSI will automatically attempt to display feedback for all actions. However, there may be use-cases where you want to disable feedback (example: you have a button that's constantly lit because the action does not report a toggle state), or where you want CSI to report the feedback state of anything other than the first action in a macro list.

Example 1. I've got a single action assigned to a widget, but want to disable feedback on an action:
```
    SomeButton SomeAction Feedback=No
```

Example 2. I only want feedback on the first action:
```
    SomeButton SomeAction
    SomeButton AnotherAction Feedback=No
    SomeButton YetAnotherAction Feedback=No
```

Example 3. I want feedback on the middle action only; so I use the new Feedback widget Property to specify which action gets it:
```
    SomeButton SomeAction Feedback=No
    SomeButton AnotherAction
    SomeButton YetAnotherAction Feedback=No
```

Example 4. I want feedback on the last action only:
```
    SomeButton SomeAction Feedback=No
    SomeButton AnotherAction Feedback=No
    SomeButton YetAnotherAction
```

## RingStyle (For Use With Encoders)
```
    Rotary|                     TrackPan RingStyle=Dot
    DisplayLower|      		TrackPanDisplay

    Toggle+Rotary|              TrackPanWidth RingStyle=BoostCut
    Toggle+DisplayLower| 	TrackPanWidthDisplay
```

The new functionality is similarly dependent on the type of feedback processor used in your .mst for a given widget.

If using **FB_Encoder**, then the available options are:
```
RingStyle=Dot
RingStyle=BoostCut
RingStyle=Fill
RingStyle=Spread
```

## BarStyle (For Use With FaderPort8/16 Value Bars)
If using **FB_FaderportValueBar**, then the available options are:
```
BarStyle=Normal
BarStyle=BiPolar
BarStyle=Fill
BarStyle=Spread
```

## FaderPort Display Mode (For Use With FaderPort8/16 Stribble Strips)
If using **FB_FP8ScribbleStripMode**, then the available options are:
```
Mode=0
Mode=1
Mode=2
....
Mode=8
```

## TextAlign (For Use With FaderPort8/16 Stribble Strips)
If using **FB_FP8ScribbleLine1**, etc., then the available options are:
```
TextAlign=Center
TextAlign=Left
TextAlign=Right

TextInvert=Yes
TextInvert=No
```

## SCE24 Off Color

## SCE24 On Color

## SCE24 DisplayText

## SCE24 TopMargin

## SCE24 BottomMargin

## SCE24 Font

## SCE24 TextColorOff

## SCE24 TextColorOn

## SCE24 BackgroundColorOff

## SCE24 BackgroundColorOn

## SCE24 RingStyle

## SCE24 LEDRingColor

## SCE24 LEDRingColors

## SCE24 Push

## SCE24 PushColor

## SCE24 TopMargin

## SCE24 BottomMargin

## SCE24 Font

## SCE24 TextColor

## SCE24 BackgroundColor