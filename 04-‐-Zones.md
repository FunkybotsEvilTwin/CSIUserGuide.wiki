# Zones

Zones are where we perform two primary tasks:

- Mapping widgets defined in `surface.txt` files to specific actions when invoked (pressed, rotated, etc.).
- Grouping multiple action/widget mappings into related groups for easier organization.

## Mapping an Action to A Control (Widget)

Widgets and their associated actions are defined within zones. A zone serves as a container for related widget-action mappings, allowing a structured approach to assigning functions to your control surface.

Here I'm assigning a widget named "PlayButton" to the CSI "Play" action.
````
    PlayButton     Play
````

However, we can't just have that anywhere. We need to put that mapping in a zone. Example: the Home zone.
````
Zone Home
    PlayButton     Play
ZoneEnd
````

## One Zone Per File

Each `.zon` file must contain only one zone. This approach simplifies management and allows for easier sharing or modification of individual zones without impacting others. 

```
Home.zon
Track.zon
TrackSend.zon
TrackReceive.zon
TrackFXMenu.zon
SelectedTrackSend.zon
SelectedTrackReceive.zon
SelectedTrackFXMenu.zon
Buttons.zon
MasterTrack.zon
Marker.zon
FocusedFXParam.zon
``` 
Each zone must have a header row with the word `Zone` followed by the zone name (no spaces allowed). And a footer row that reads `ZoneEnd`.
```
Zone Home

ZoneEnd
```

## Zone Types

* **Home**- This zone is required and is the 'starting state' for CSI
* **Buttons**- This zone is generally used for assigning buttons to CSI and Reaper actions
* **Track**- Used when you want to control multiple channels across multiple widgets (e.g. 8 faders assigned to 8 channels)
* **SelectedTrack**- Used for controlling the selected track in Reaper (commonly used for 1 fader surfaces)
* **MasterTrack**- This is for assigning the master track fader to your surface
* **MasterTrackFXMenu**- This is for assigning FX on the master track. Note: there is no Reaper API which would allow CSI to access Monitor FX so these cannot currently be mapped.
* **SelectedTrackFXMenu**- Used for activating FX.zon files - shows the FX slots of the selected channel
* **SelectedTrackSend**- Used for controlling the various sends on the selected channel
* **SelectedTrackReceive**- Used for controlling the various Receives (if any) on the selected channel
* **TrackFXMenu**- Used for activating FX.zon files - shows the same FX Slot across multiple channels
* **TrackSend**- Used for controlling the same Send slot across multiple channels
* **TrackReceive**- Used for controlling the same Receive slot across multiple channels  
* **Custom** - This is a specialty AssociatedZone type allowing you to have a custom AssociatedZone. Its scope is limited to the SelectedTrack.
* **LearnFXParams**- Used to enter the Learn Mode for FX
* **SelectedTrackFX**- This AssociatedZone does not need to be defined in the AssociatedZone list in the Home zone. It works to enable any FX on the selected track you have a mapping for and relies on the fx.zon.

## Home Zone, IncludedZones

Every surface requires a Home zone as the default state. This zone initializes the surface by including other zones and defining GoZones for additional functionality. Place all of the .zon files that will be included in your Home zone within the CSI\HomeZones\ folder.

Below is an example of a typical MCU-style home.zon. The "Track" zone will use the displays and widgets when the Home zone is active, but if you want to call up an FX menu, Sends, or Receives to then takeover over some of the widgets, they need to be listed as AssociatedZones as shown below. When configured like this, the AssociatedZones function as "radio-button" style zones, where only one can be active at a given time (example: SelectedTrackSends or SelectedTrackReceives - not both simultaneously).
```
Zone Home
    IncludedZones
       Buttons
       Track
       MasterTrack
    IncludedZonesEnd
ZoneEnd
```

On the other hand, here's an example of a home.zon where the Track zone, SelectedTrackFXMenu, and SelectedTrackSend zones are all activate in the home.zon itself. For this particular device/use-case, RowA of the surface covers the Track zone, RowB covers the SelectedTrackFXMenu, and RowC covers SelectedTrackSend and I wanted all 3 active simultaneously which is why we have all 3 listed as IncludedZones in the Home.zon versus AssociatedZones in the prior example.
```
Zone "Home"
    IncludedZones
        "Buttons"
        "Track"
        "SelectedTrackFXMenu"
        "SelectedTrackSend"
    IncludedZonesEnd
ZoneEnd
```

The Home.zon is also a great place to define actions assigned to [[Virtual Widgets]] to set the starting state of your surface. Example: you can use it to disable FocusedFXMapping on initialization.
```
Zone Home
    OnInitialization     DisableFocusedFXMapping

    IncludedZones
       Track
       MasterTrack
    IncludedZonesEnd

```

## GoZones

GoZones are predefined zones with specific purposes, such as controlling track sends, receives, or FX menus. Place all of your GoZones that are **not** part of your HomeZones within the CSI\GoZone folder.

Any GoZones must be defined within a GoZones.zon file, that exists in your GoZones folder.
```
Zone GoZones
    SelectedTracks
    SelectedTrackSend
    SelectedTrackReceive
    SelectedTrackFXMenu
    MasterTrackFXMen
    TrackSend
    TrackReceive
    TrackFXMenu
    VCA
    Folder
    SelectedTrackTCPFX
ZoneEnd
```

## Activating Zones

To activate zones, use the appropriate CSI actions. Predefined zones have dedicated actions for quick activation. Custom zones can be activated using similar actions defined within your configuration.

```
Zone you want to activiate...   ActionName...
Home                            GoHome
SelectedTrackFXMenu             GoZone SelectedTrackFXMenu
SelectedTrackSend               GoZone SelectedTrackSend
SelectedTrackReceive            GoZone SelectedTrackReceive
TrackFXMenu                     GoZone TrackFXMenu
TrackReceive                    GoZone TrackReceive
TrackSend                       GoZone TrackSend
MasterTrackFXMenu               GoZone MasterTrackFXMenu
SelectedTrackTCPFX              GoZone SelectedTrackTCPFX
SelectedTrackFX                 GoZone SelectedTrackFX
LearnFXParams                   GoZone LearnFXParams
```

## FX Zones
FX zone file names can be whatever you'd like them to, but the FX zone name in the .zon file itself must match the plugin name in Reaper exactly. See [Manual FX Mapping](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Mapping:-Manual) for more information on how to create an FX.zon.

## SubZones
SubZones are custom zones that can be called up from their parent zone. They have no fixed naming convention like the AssociatedZones. If your SubZone name includes a space, wrapping the name in quotes is required (e.g. if your zone name is "Mix Zone"), however, it's a common CSI practice to include quotes in all zone names, though technically not required. 

First, the SubZones need to be defined and within the parent zone (lines 2-4 below). You also need a way to activate the SubZone using the [[GoSubZone|Navigation-Actions#gosubzone-leavesubzone]] action (in this case, the Zoom button). Here is one example where a "Zoom" subzone is being called from the buttons.zon:
```
Zone "Buttons"
    SubZones
       "Zoom"
    SubZonesEnd

    Zoom        GoSubZone "Zoom"
ZoneEnd
```

The SubZone itself would look like any other standalone .zon file. Below is our Zoom.zon example. Also note that once we are in one of those custom SubZones, we need a way to exit the SubZone. You may want to use the same button you used to activate the SubZone and assign that to the [[LeaveSubZone|Navigation-Actions#gosubzone-leavesubzone]] action in order for it to behave like a toggle. 
```
Zone "Zoom"
     Up                      Reaper 40111     // Zoom in vertical
     Down                    Reaper 40112     // Zoom out vertical
     Left                    Reaper 1011      // Zoom out horizontal
     Right                   Reaper 1012      // Zoom in horizontal
     
     Shift+Up                Reaper 40113     // View: Toggle track zoom to maximum height
     Shift+Down              Reaper 40110     // View: Toggle track zoom to minimum height
     Shift+Left              Reaper 40295     // View: Zoom out project
     Shift+Right             Reaper 41190     // View: Set horizontal zoom to default project setting

     Zoom LeaveSubZone
ZoneEnd
```

If you have multiple SubZones, you can go directly from SubZone to SubZone, as long as each SubZone is contained within the same enclosing Zone. Example: you can have "Zoom", "Marker", and "Scroll" SubZones, and navigate directly from SubZone to SubZone without needing to return home.

SubZones are also commonly used in FX, for example, where a mastering suite plugin may have lots of different sections and more automation than you have on your surface. In those instances, you could create a "compressor" SubZone, and a "limiter" SubZone, etc. See [FX SubZones](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Mapping:-Manual#fx-subzones) for more information.

## A Slightly More Useful Example

As great as it is to get that first action happening when you press a Surface button, let’s look at a slightly more interesting example. A common surface setup might include a Home.zon that has various CSI and Reaper actions that can be called up from the surface. Some of these buttons may even call other zones. Here's an excerpt of a Home.zon:

````
Zone Home
    OnInitialization     ToggleRestrictTextLength 7
    OnInitialization     ToggleEnableFocusedFXMapping
    OnInitialization     SetLatchTime 100

    IncludedZones
       Track
       MasterTrack
    IncludedZonesEnd

   
//  Encoder Assign Buttons

    Track                       ClearModifiers 
    Track                       GoHome
    Track                       DisableFocusedFXParamMapping Feedback=No
    Global+Track                GoZone SelectedTracks                             
    Pan                         GoZone Folder
    Global+Pan                  GoZone VCA                    
    EQ                          GoZone SelectedTrackReceive
    Global+EQ                   GoZone TrackReceive
    Send                        GoZone SelectedTrackSend
    Global+Send                 GoZone TrackSend  
    Plugin                      GoZone SelectedTrackFXMenu
    Global+Plugin               GoZone TracGoSelectedTrackFXkFXMenu                              
    Instrument                  LearnFocusedFX

//  Display Section

    nameValue                   Reaper 40696                // Track: Rename last touched track
    AssignmentDisplay           GlobalModeDisplay 
    TimeDisplay                 MCUTimeDisplay
    smpteBeats                  CycleTimeDisplayModes

 
//  View Buttons
 
    GlobalView                  Global
                                
    MidiTracks                  ClearModifiers
    MidiTracks                  AllSurfacesGoHome
    MidiTracks                  Reaper _S&M_WNCLS4          // Closes all(!) FX chain windows
    MidiTracks                  Reaper _S&M_WNCLS3          // Closes all(!) floating FX windows  
    Inputs                      GoZone SelectedTrackTCPFX
    AudioTracks                 GoZone MasterTrackFXMenu
    AudioInstrument             ToggleEnableFocusedFXMapping
    Aux                         ToggleEnableFocusedFXParamMapping
    Busses                      ToggleScrollLink
    Outputs                     GoSelectedTrackFX
    User                        ClearSelectedTrackFX
           
// Function Buttons

    F1                          Reaper 40454                // Screenset 1
    F2                          Reaper 40455                // Screenset 2
    F3                          Reaper 40456                // Screenset 3
    F4                          Reaper 40457                // Screenset 4 
    F5                          Reaper 40021                // File: Project settings..
    F6                          Reaper 43466                // Item Edit: Phase alignment
    F7                          Reaper 40293                // Track: View routing and I/O for current/last touched track
    F8                          Reaper 40327                // View: Show track group manager window

...
````

As another example, I might define Track zone that collects all my track faders and related widgets into a single group, again because for me they are all related to controlling my tracks. 
````
Zone "Track"
    DisplayUpper|               TrackNameDisplay
    Fader|Touch+DisplayLower|   TrackVolumeDisplay
    DisplayLower|               MCUTrackPanDisplay
    VUMeter|                    TrackOutputMeterMaxPeakLR
    Fader|                      TrackVolume 
    Flip+Fader|                 TrackPan 
    Rotary|                     MCUTrackPan
    RotaryPush|                 ToggleMCUTrackPanWidth
    RecordArm|                  TrackRecordArm
    Solo|                       TrackSolo
    Mute|                       TrackMute
    Select|                     TrackUniqueSelect
    Shift+Select|               TrackRangeSelect
    Control+Select|             TrackSelect
ZoneEnd
````

Note the | character after the name of the widgets. These will get replaced with the actual number derived from the number of channels you entered during setup. It is simply a shorthand way of reducing typing. So for example if you specified 8 channels this line:
```
Fader|  TrackVolume
```
will cause this to be generated automatically by CSI...
```
Fader1  TrackVolume

Fader2  TrackVolume

Fader3  TrackVolume

Fader4  TrackVolume

Fader5  TrackVolume

Fader6  TrackVolume

Fader7  TrackVolume

Fader8  TrackVolume
```

## Adding Comments to Zones
When triggering custom actions or using actions whose meanings may otherwise not be obvious, it's a good idea to add comments to your in your .zon files. CSI allows for two types of comments:

1. / Lines that begin with a forward slash are completely ignored by CSI and are good for commenting sections of code. **Hint:** these also work in `surface.txt` files.
2. // Trailing comments are preceeded by two forward slashes and can be used after an action in a .zon file

Here is an example from a .zon file that uses both types of comments.

````
Zone "Home"

/ Using the GlobalView button to activate the Home zone and then run the actions to close the floating FX windows.
    GlobalView                  GoHome
    GlobalView                  Reaper _S&M_WNCLS3          // Close all floating FX windows
    GlobalView                  Reaper _S&M_WNCLS4          // Close all FX chain windows
    GlobalView                  Reaper _S&M_TOGLFXCHAIN     // Toggle FX Chain for selected tracks     
````