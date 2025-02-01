# CSI V7 RC Version 1/31/2025

## Surface.txt Files Replace .mst/.ost Files
Your older .mst or .ost files in surfaces are now [[surface.txt|06-‐-Surface.txt-Files]] files. They are all named surface.txt and will live inside a surface folder for your device. 

## New Folder Structure.
The folder structure is different in the new version - instead of some files being split out between Surfaces and Zones, everything lives in the Surfaces\[DeviceName]\ folder. There's an FXZones folder, HomeZones folder, and a GoZones folder. Stick your .zon files in there. See the [[Installation and Folder Structure|02-‐-Installation-and-Folder-Structure#installing-csi-support-files]] page for more details.

## GoZone Action
The old GoAssociatedZone action is replaced with just `GoZone`. Update your zone files. See [[Activating Zones|04-‐-Zones#activating-zones]] for more details.

## GoZone Zone
AssociatedZones/AssociatedZonesEnd syntax in the Home zone is gone. There's a new GoZones.zon file where you list all of those. Put the zone files in the GoZones folder. See the [[Home Zones|04-‐-Zones#home-zone-includedzones]] and [[GoZones|04-‐-Zones#gozones]] pages for more details.

## Enhanced FX Learning
FX Learn is much improved. Learn about it on the [[Learn Mode|FX-Mapping:-Learn-Mode]] page.

## Automap Deprecated
Automap has been deprecated. The new FX Learn system is meant to act as a replacement.

## LastTouchedFXParam Replaces FocusedFXParam
`FocusedFXParam` has been renamed `LastTouchedFXParam`. Update your zone files. See [[LastLastTouchedFXParam|FX-Mapping-Actions#lasttouchedfxparam-toggleenablelasttouchedfxparammapping-disablelasttouchedfxparammapping]].

## Buttons Now Included in Home Zones
It is now recommended that "Buttons" just be added directly to the Home zone, rather than being an IncludedZone. This change is entirely optional. It still works the old way as an included zone.

## New CSI.ini Format
New `csi.ini` format and modified broadcast/listen options. You are advised to setup your CSI devices anew for the new version.

## Under the Hood Performance Improvements and Changes
Various under-the-hood and performance changes. This is a complete rewrite of CSI.

---
