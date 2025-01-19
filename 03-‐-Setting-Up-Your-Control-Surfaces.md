# CSI Control Surface Settings

This page explains how to use the CSI Control Surface Settings screen within Reaper. This screen is where you will configure your MIDI and OSC devices for use within CSI, as well as set up device preferences and advanced Broadcast/Listen options.

### Quick Navigation
- [[Surfaces|03-‐-Setting-Up-Your-Control-Surfaces#surfaces]] 
- [[Pages|03-‐-Setting-Up-Your-Control-Surfaces#pages]] 
- [[Assignments|03-‐-Setting-Up-Your-Control-Surfaces#assignments]] 
- [[Advanced Settings (Broadcast and Listen)|03-‐-Setting-Up-Your-Control-Surfaces#advanced-settings-broadcast-and-listen]] 
- [[CSI.ini|03-‐-Setting-Up-Your-Control-Surfaces#csiini]] 

## Accessing the CSI Control Surface Settings

1. Open Reaper.
2. Navigate to **Preferences > Control/OSC/Web**.
3. If you've already set up CSI, you should see an option for **Control Surface Integrator**. Highlight this row. If you have not set up CSI, please see the [[Installation and Folder Structure|02-‐-Installation-and-Folder Structure]] page first.
4. Click the **Edit** button. The window below should appear (Note: your surface setup may differ).

![CSI Preferences Screen](https://i.imgur.com/Uq4IsIm.png)

---

## Surfaces

The **Surfaces** section on the left is where you add MIDI and OSC surfaces to your CSI setup. This is where you define the MIDI ports and/or OSC IP address and ports. Before adding any surfaces, ensure you have at least one Page under the Pages section.

### Surface Buttons
- **Add MIDI** - Adds a MIDI or MCU surface.
- **Add OSC** - Adds an OSC device (e.g., a phone, tablet, or the local PC).
- **Edit** - Edits the selected surface.
- **Remove** - Removes the selected surface.

### MIDI Surface Settings
When you add or edit a MIDI surface, the window below appears.  
*Note: To enable CSI access to your device's MIDI ports, the device's input and output ports must be disabled in Reaper's **Preferences > MIDI Devices**.*

![Add MIDI Device Screen](https://i.imgur.com/Rih0CP2.png)

- **Name** - Name for your MIDI device as it will appear in CSI.
- **MIDI In** - MIDI input port for your device.
- **MIDI Out** - MIDI output port for your device.
- **Number of Channels** - Number of channels on the surface.
- **Display Refresh Rate** - Surface refresh rate in Hz (default: 15 Hz).
- **Max Messages Per Run** - Adjust if MIDI messages are dropped (default: 200).

### OSC Surface Settings
When you add or edit an OSC surface, the window below appears.

![Add OSC Device Screen](https://i.imgur.com/rD1IwJq.png)

- **Name** - Name for your OSC device as it will appear in CSI.
- **Type** - Select between a generic OSC device or the Behringer X32.
- **Number of Channels** - Number of channels on your OSC device.
- **Remote Device IP** - IP address for your OSC device (e.g., phone, tablet, or local PC running TouchOSC).
- **CSI Receives on Port** - Port number CSI listens to for OSC messages. Must match the sending port of the OSC device.
- **CSI Sends on Port** - Port number CSI sends OSC messages to. Must match the receiving port of the OSC device.
- **Maximum Packets** - Default: 0. Adjust to troubleshoot dropped OSC messages (e.g., 10, 80, 200).

> **Note:** Setting up or changing an OSC device requires a full restart of Reaper. The "Refresh all surfaces" action does not refresh OSC setup changes.

---

## Pages

In CSI, a Page is the highest hierarchy level, with each Page containing one or more surfaces. Each surface has an `.mst` (for MIDI/MCU) or `.ost` (for OSC) file that describes the surface properties and a zone folder defining its functionality in Reaper.

### Why Use Pages?
- Enable/disable different surfaces depending on tasks.
- Assign different actions or zone folders per Page.
- Define surface capabilities uniquely for each Page.

**Important Notes:**
- The current Page is saved within your Reaper project. Example: If you save a project with CSI on your "MixPage," CSI will reopen on the "MixPage" instead of the default "HomePage."
- CSI includes a default Page called "HomePage." If missing, create a "HomePage" for consistency.

### Page Buttons
- **Add** - Creates a new Page. At least one Page is required.
- **Edit** - Edits settings for the selected Page.
- **Remove** - Removes the selected Page.

![CSI Settings Add Page](https://i.imgur.com/sTeeYJ3.png)

### Page Settings
- **Page Name** - Name of the Page.
- **CSI Follows Track Manager Show/Hide** - Set MCP or TCP visibility tracking.
- **Bank with Other Surfaces** - Enable to apply banking across all Pages.
- **Ensure Selected Track Visible in Both CSI and Reaper** - Ensures track visibility synchronization between CSI and Reaper.
- **Surface and Reaper Mixer Scroll Together** - Synchronizes scrolling between CSI and Reaper.

---

## Assignments

The **Assignments** section assigns surfaces to Pages and selects which `.mst` and `.zon` files they will use.

### Assignment Buttons
- **Add** - Adds a new surface to the selected Page.
- **Edit** - Edits the selected surface.
- **Remove** - Removes the selected surface.

### Surface Assignment
When you add a surface, the window below appears.

![CSI Surface Assignment](https://i.imgur.com/fIpr3E6.png)

- **Surface Selector** - Dropdown to select available surfaces.
- **Channel Offset** - Adjust for multi-surface setups (e.g., MCU + Extender).
- **Zone Selector** - Assign a Zone folder for the surface.

---

## Advanced Settings (Broadcast and Listen)

The **Advanced** button configures how multiple surfaces communicate and behave in CSI. Surfaces can be set as "Broadcasters" to send commands or "Listeners" to receive commands.

### Advanced Settings Window
![CSI Broadcast and Listen](https://i.imgur.com/s5DzDnd.png)

- **Broadcasters** - Surfaces sending commands. Add or remove surfaces from the Broadcasters list.
- **Listeners** - Surfaces receiving commands. Add or remove surfaces from the Listeners list.

By default, surfaces broadcast at the Page level, and a Broadcaster will not listen to itself unless explicitly set to.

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