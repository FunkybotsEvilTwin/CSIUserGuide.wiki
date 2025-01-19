**PAGE UNDER CONSTRUCTION FOR CSI V7**

This page will explain how to use the CSI Control Surface Settings screen within Reaper. This screen is where you will configure your MIDI and OSC devices for use within CSI, as well as setting up some device preferences and advanced Broadcast/Listen options.

This page can be accessed via the following steps:

1. Open Reaper
2. Go to **Preferences>Control/OSC/web**
3. If you've already setup CSI, you should see an option for **Control Surface Integrator**, highlight this row. If you have not setup CSI, please see the [[Installation and Folder Structure|02-‐-Installation-and-Folder Structure]] page first.
4. Click the **Edit** button. The below window should appear (Note: your surface setup will differ).

![CSI Preferences Screen Print](https://i.imgur.com/Uq4IsIm.png)

Use the links below to jump to a specific topic on this page.
* [[Surfaces|03-‐-Setting-Up-Your-Control-Surfaces#surfaces]] 
* [[Pages|03-‐-Setting-Up-Your-Control-Surfaces#pages]] 
* [[Assignments|03-‐-Setting-Up-Your-Control-Surfaces#assignments]] 
* [[Advanced Settings (Broadcast and Listen)|03-‐-Setting-Up-Your-Control-Surfaces#advanced-settings-broadcast-and-listen]] 
* [[CSI.ini|03-‐-Setting-Up-Your-Control-Surfaces#csiini]]

---

## Surfaces
The **Surfaces** section on the left is where you will add MIDI and OSC surfaces to your CSI setup. This is where you will define the MIDI ports, and/or OSC IP address and ports. Before adding any surfaces, be sure to have at least one Page under the Pages section.

* **Add MIDI** - click this button to add a MIDI or MCU surface.
* **Add OSC** - click this button to add an OSC device (can be a phone, tablet, or even the local PC)
* **Edit** - With a surface selected, click Edit to make changes to the surface
* **Remove** - With a surface selected, click Remove to remove the surface from CSI

### MIDI Surface Settings
When you Add or Edit a MIDI surface, the below window will appear. Note: in order for CSI to access your device's MIDI ports, the device's in and out ports must be disabled in Reaper's **Preferences>MIDI Devices**.

![Add MIDI Device Screen Print](https://i.imgur.com/Rih0CP2.png)

* **Name** - enter a name for your MIDI device as you want it to appear within CSI.
* **MIDI In** - select the MIDI in port for your device.
* **MIDI Out** - select the MIDI out port for your device.
* **Number of Channels** - sets the number of channels that exist on the surface
* **Display Refresh Rate** - controls the refresh rate of the surface in Hz (default is 15Hz)
* **Max Messages Per Run** - adjust this setting if MIDI messages are getting dropped (default is 200)

### OSC Surface Settings
When you Add or Edit an OSC surface, the below window will appear.

![Add OSC Device Screen print](https://i.imgur.com/rD1IwJq.png)

* **Name** - enter a name for your MIDI device as you want it to appear within CSI.
* **Type** - select between a generic OSC device or the Behringer X32
* **Number of Channels** - enter the number of channels on your OSC device
* **Remote device IP** - enter the IP address for your OSC device. This can be a phone, tablet, or even the local PC's IP address in the case of running TouchOSC on the same laptop or PC as Reaper.
* **CSI receives on port** - enter the port number that CSI should be listening for OSC messages on. This must match the port number that the OSC surface is sending on.
* **CSI sends on port** - enter the port number that CSI should be sending OSC messages to. This must match the port number that the OSC surface is receiving on.
* **Maximum Packets** - keep it at the default value of 0. If you begin to experience dropped OSC messages, experiment with different settings (e.g. 10, 80, 200). 

If you have a problem with two-way communication between CSI and your OSC device, ensure that you've got the IP address set correctly in both CSI and the OSC device and you've got your send/receive ports setup correctly on both as well. If everything is setup correctly, you may need to try different receive and send ports on both devices.

---
> **Note:** Setting up or making changes to an OSC device requires a full restart of Reaper. The "Refresh all surfaces" action is not enough to refresh OSC setup changes.
---

---

## Pages
In CSI, a Page is the highest level of the hierarchy - with each Page containing one or more surfaces, and each surface having an .mst (if MIDI/MCU) or .ost (if OSC) file which describes the surface properties as well as a zone folder defining what exactly that surface will do in Reaper. CSI requires that at least one page exist (called "HomePage" by default) before surfaces can be added. 

But CSI also allows you to create multiple Pages, with each Page containing the configuration information for whatever Surfaces and Actions you want CSI to recognize. Only one Page can be active in Reaper at any time, but you can switch between Pages easily and instantaneously similar to activating a zone. 

Pages allow you to have....

* Different surfaces enabled/disabled depending on what you're doing - i.e. different surfaces enabled on each Page
* Different actions assigned to your surface depending on what your doing - i.e. different zone folders for one or more surfaces on each Page
* Surface capabilities defined differently on each page - i.e. different .mst and/or files for one or more on each Page

**Note:** The current Page is saved within your Reaper project. Example: if you save a project while CSI is on your "MixPage", upon reopening said project, CSI will start out on your "MixPage" instead of the default "HomePage".

* **Add** - click this button to add a new page. You are required to have at least one page in CSI, typically a Homepage.
* **Edit** - click this button to edit the Page settings (more on these below) for the selected page
* **Remove** - with a Page selected, click Remove to remove the page from CSI

### Page Settings
Clicking the Add or Edit buttons, opens the page settings dialog.
![CSI Settings Add Page Image](https://i.imgur.com/sTeeYJ3.png)

* **Page Name** - this is where you would edit the name of the page
* **CSI Follows Track Manager Show/Hide** - select MCP if you want CSI to follow the track visibility based on Reaper's Mixer Control Panel (MCP). Select TCP if you want CSI to follow the track visibility of the Track Control Panel (TCP)
* **Bank with Other Surfaces** - check this box if you'd like banking to impact all pages. 
* **Ensure Selected Track Visible in Both CSI and Reaper** - this option will keep the selected track visible on both the surface and Reaper. Leaving this unchecked, the CSI will not automatically bank your surface to the selected track.
* **Surface and Reaper Mixer Scroll Together** - If you would like Reaper and your Control Surface to scroll together, select this option. However, it's important to note that if there are more tracks visible on screen than you have surface channels for, you may not be able to bank your surface to all tracks. For this reason, I'd suggest keeping this off by default.

CSI's included support files should already have a page called "HomePage" created for you to make first-time setup easy. If not there, as a best practice, your first page should be called "HomePage" (if anything just for consistency). Any pages you create beyond that can be named whatever you'd like.

Now you can begin adding surfaces (Add MIDI or Add OSC buttons) and selecting which .mst/.osc and Zone folder each Page will utilize. Remember: you can use completely different .mst files and/or Zone folders for each Page, completely changing how each surface will work on each Page. 

See [[Installation|Installation-and-Setup]] for instructions on how to setup a surface.

The last thing needed for Pages to work are the required [[Navigation Actions|Navigation-Actions#gopage-nextpage-pagenamedisplay]] on your surface to change between Pages in CSI.

---

## Assignments
The **Assignments** section of the **Control Surface Settings** window is where you select which surface will appear on each Page, and which set of .mst and .zon files they will use on that Page. 

* **Add** - click this button to add a new surface to the selected Page.
* **Edit** - with a surface selected, click this button to Edit that surface.
* **Remove** - with a surface selected, click this button to Edit that surface.

### Surface Assignment Screen
When you Add a new surface to the selected Page via the Assignment section, the below window will appear.
![CSI Surface Assignment Page Image](https://i.imgur.com/fIpr3E6.png)

* **Surface Selector** - select from the available surfaces using this dropdown.
* **Channel Offset** - when using multiple surfaces, this value is used to allow CSI to span more than one surface. For a single surface setup, or a setup where you don't want CSI to span multiple surfaces, keep this value at 0. In a setup such as an MCU and an Extender, the surface on the left would have a Channel Start Position of 0, while the surface to the right have a value of 8.
* **Zone Selector** - select the Surface folder with the zones for this device

---

## Advanced Settings (Broadcast and Listen)
The **Advanced** button on the Control Surface Settings screen contains features for dictating how multiple surfaces talk to each other and behave within CSI. Each surface can be set to "Broadcast" specific commands to other surfaces, and each surface can be set to listen to some or all of those broadcasted commands. 

By default, surfaces in CSI operate at the page level. When you designate a Surface a Broadcaster, it Broadcasts everything, all the time, to all of its Listeners (including itself, if it is in the Listeners Surface list). And it's important to note that once a surface is setup as a "Broadcaster", it stops listening to itself unless specifically told to. This is intentional and designed for one surface to fire off commands to other surfaces, without executing that command/action itself.

Clicking the Advanced button opens the below window:
![CSI Broadcast and Listen Setup Screen](https://i.imgur.com/s5DzDnd.png)

* **Broadcasters** - Broadcasters are surfaces which will send commands to other surfaces. Use this dropdown to select the surface you'd like to define as a Broadcaster, then click the **Add** button to add it to the list. With a Broadcaster selected, the **Remove** button will remove it from the list.

* **Listeners** - Listeners are surfaces which have been designated to receive commands from Broadcasters. Use this dropdown to select the surface you'd like to define as a Listener, then click the **Add** button to add it to the list. With a Listener selected, the **Remove** button will remove it from the list.

* **"Listens to"** - with a Listener surface selected, the various checkboxes here will define what the listener does in response to actions/commands from any Broadcast surfaces. 

### Listen To Checkbox Options

* **SelectedTrackFX** - the Listener will respond to the **GoAssociatedZone SelectedTrackFX** action.
* **SelectedTrackSends** - the Listener will respond to the **GoAssociatedZone SelectedTrackSend** action.
* **SelectedTrackReceives** - the Listener will respond to the **GoAssociatedZone SelectedTrackReceive** action.
* **FXMenu** - the Listener will respond to the **GoAssociatedZone SelectedTrackFXMenu** and **GoFXSlot** actions.
* **GoHome** - the Listener will respond to **GoHome** actions from the Broadcaster surface(s).
* **ModSquad** - used to create Modifer groups between one or more surfaces

If you wanted two or more surfaces to mirror each other and act as a single unit, you would need to add all surfaces as broadcasters AND listeners, making sure they were all listening to the same checkbox items from the list above. 

---

## CSI.ini
All of the Page, Surface, Assignment, and Broadcast/Listen settings are ultimately stored in a file called csi.ini stored within the CSI sub-folder inside the Reaper Resource Path. The CSI.ini gets created when you setup CSI for the first time and shouldn't require direct user editing, however, if you want to understand how the csi.ini works, or need to troubleshoot, read on! 

Below is an example CSI.ini.
```
Version=7.0

SurfaceType=MIDI SurfaceName=X_Touch_One SurfaceChannelCount=1 MidiInput=7 MidiOutput=9 MIDISurfaceRefreshRate=15 MaxMIDIMesssagesPerRun=200 
SurfaceType=MIDI SurfaceName=X_Touch SurfaceChannelCount=8 MidiInput=25 MidiOutput=26 MIDISurfaceRefreshRate=15 MaxMIDIMesssagesPerRun=200 
SurfaceType=MIDI SurfaceName=MFTwister SurfaceChannelCount=8 MidiInput=6 MidiOutput=8 MIDISurfaceRefreshRate=15 MaxMIDIMesssagesPerRun=200 
SurfaceType=OSC SurfaceName=MFTwister_iPad SurfaceChannelCount=8 ReceiveOnPort=8008 TransmitToPort=9009 TransmitToIPAddress=192.168.1.168 MaxPacketsPerRun=0 

PageName=Home PageFollowsMCP=Yes SynchPages=No ScrollLink=Yes ScrollSynch=Yes
	Surface=X_Touch_One SurfaceFolder=X_Touch_One ZoneFolder=X_Touch_One FXZoneFolder=X_Touch_One StartChannel=0
	Surface=X_Touch SurfaceFolder=X_Touch ZoneFolder=X_Touch FXZoneFolder=X_Touch StartChannel=0
	Surface=MFTwister SurfaceFolder=FXTwister_MFT ZoneFolder=FXTwister_MFT FXZoneFolder=FXTwister_MFT StartChannel=0
	Surface=MFTwister_iPad SurfaceFolder=FXTwister_iPAD ZoneFolder=FXTwister_MFT FXZoneFolder=FXTwister_MFT StartChannel=0

	Broadcaster=MFTwister
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 

	Broadcaster=MFTwister_iPad
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 

	Broadcaster=X_Touch_One
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=X_Touch_One GoHome=Yes SelectedTrackSends=Yes SelectedTrackReceives=Yes FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=X_Touch GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 

	Broadcaster=X_Touch
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=X_Touch GoHome=Yes SelectedTrackSends=Yes SelectedTrackReceives=Yes FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=X_Touch_One GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 

```

The CSI version number is included in the first row. If missing, CSI will throw up an error when Reaper starts.

Next, you see...
```
SurfaceType=MIDI SurfaceName=X_Touch_One SurfaceChannelCount=1 MidiInput=7 MidiOutput=9 MIDISurfaceRefreshRate=15 MaxMIDIMesssagesPerRun=200 
```

This tells CSI that the user has configured a MIDI surface, named this device "X-TouchOne", it's got a channel count of 1, that device uses MIDI in port 7 for incoming messages and MIDI out port 9 for outbound messages, a surface refresh rate of 15hz, and 200 Max MIDI messages per run. All of the data we configured in the MIDI device setup above.

There's also an OSC device in this setup.
```
SurfaceType=OSC SurfaceName=MFTwister_iPad SurfaceChannelCount=8 ReceiveOnPort=8008 TransmitToPort=9009 TransmitToIPAddress=192.168.1.168 MaxPacketsPerRun=0 
```

This is telling CSI that there is an OSC surface that the user has named "MFTwister_iPad", the channel count is 8, that receives on port 8008, transmits to port 9009, and that iPad has an IP Address of 192.168.1.168.

Next, each Page in CSI is defined, with the surfaces, .mst file, and zone folder that will be used for each page.
```
PageName=Home PageFollowsMCP=Yes SynchPages=No ScrollLink=Yes ScrollSynch=Yes
	Surface=X_Touch_One SurfaceFolder=X_Touch_One ZoneFolder=X_Touch_One FXZoneFolder=X_Touch_One StartChannel=0
	Surface=X_Touch SurfaceFolder=X_Touch ZoneFolder=X_Touch FXZoneFolder=X_Touch StartChannel=0
	Surface=MFTwister SurfaceFolder=FXTwister_MFT ZoneFolder=FXTwister_MFT FXZoneFolder=FXTwister_MFT StartChannel=0
	Surface=MFTwister_iPad SurfaceFolder=FXTwister_iPAD ZoneFolder=FXTwister_MFT FXZoneFolder=FXTwister_MFT StartChannel=0
```

```
PageName=Home PageFollowsMCP=Yes SynchPages=No ScrollLink=Yes ScrollSynch=Yes
```
The page name is "Home", visibility follows the MCP, we're not syncing pages, scroll link is enabled, and scroll synchronization is enabled.

```
	Surface=X_Touch_One SurfaceFolder=X_Touch_One ZoneFolder=X_Touch_One FXZoneFolder=X_Touch_One StartChannel=0
```

This says the X-Touch One surface gets included in the Home Page and uses the X_Touch_One folder for the Surface, Zone, and FX Zone folders. And it starts on channel 0.

If you had multiple pages defined, they would follow this same format and simply repeat.

Broadcasters and Listeners are also defined in the csi.ini as shown below. Each Broadcaster is it's own group, as shown in the top line. Immediately below this, are the listeners that belong to that Broadcast group and which of the checkbox items they are listening to.
```
	Broadcaster=MFTwister
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 

	Broadcaster=MFTwister_iPad
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 

	Broadcaster=X_Touch_One
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=X_Touch_One GoHome=Yes SelectedTrackSends=Yes SelectedTrackReceives=Yes FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=X_Touch GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 

	Broadcaster=X_Touch
	Listener=MFTwister GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=MFTwister_iPad GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
	Listener=X_Touch GoHome=Yes SelectedTrackSends=Yes SelectedTrackReceives=Yes FXMenu=Yes Modifiers=No SelectedTrackFX=Yes 
	Listener=X_Touch_One GoHome=Yes SelectedTrackSends=No SelectedTrackReceives=No FXMenu=No Modifiers=No SelectedTrackFX=No 
```