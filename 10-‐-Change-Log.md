# CSI Change Log

This page documents the changes, updates, and improvements made to **Control Surface Integrator (CSI)** over time. Future releases will be added to this list as new versions are published.

---

## **CSI v7 RC Version – 1/31/2025**

### **Surface.txt Files Replace .mst/.ost Files**
- Older `.mst` and `.ost` files are now replaced with **surface.txt** files.
- All **surface.txt** files now reside inside a **dedicated folder** for each device.
- More details: [[surface.txt|06-‐-Surface.txt-Files]].

### **New Folder Structure**
- The folder organization has been overhauled. Instead of separate **Surfaces** and **Zones** folders, everything is now inside:
```
Surfaces[DeviceName]\
```
- Inside each device folder:
- **FXZones/** → FX parameter mappings
- **HomeZones/** → Home zone configuration
- **GoZones/** → Navigation zone mappings
- `.zon` files should be placed in their corresponding subfolders.
- More details: [[Installation and Folder Structure|02-‐-Installation-and-Folder-Structure#installing-csi-support-files]].

### **GoZone Action Replaces GoAssociatedZone**
- The `GoAssociatedZone` action is deprecated.
- It has been replaced with `GoZone`.  
- **Zone files must be updated** accordingly.
- More details: [[Activating Zones|04-‐-Zones#activating-zones]].

### **GoZones.zon Introduced**
- The old **AssociatedZones/AssociatedZonesEnd** syntax from the Home.zon has been removed.
- Instead, associated zones are now listed in a new **GoZones.zon** file.
- These should be placed inside the **GoZones** folder.
- More details:
- [[Home Zones|04-‐-Zones#home-zone-includedzones]]
- [[GoZones|04-‐-Zones#gozones]].

### **Enhanced FX Learning**
- FX Learn has been significantly improved.
- This replaces many manual mapping tasks and provides a **better user experience**.
- Advanced options were added for parameter steps, deltas, acceleration, as well color options and more for supported surfaces
- More details: [[Learn Mode|FX-Mapping:-Learn-Mode]].

### **Automap Deprecated**
- The **Automap** feature has been removed.
- The improved **FX Learn** system is the recommended replacement.

### **LastTouchedFXParam Replaces FocusedFXParam**
- The `FocusedFXParam` action has been renamed **LastTouchedFXParam**.
- **Zone files must be updated** accordingly.
- More details:  
- [[LastTouchedFXParam|FX-Mapping-Actions#lasttouchedfxparam-toggleenablelasttouchedfxparammapping-disablelasttouchedfxparammapping]].

### **Buttons Now Included in Home Zones**
- **Recommended change**: Buttons should now be added directly to the **Home Zone** instead of being an IncludedZone.
- **Optional**: The old method using IncludedZones **still works**.

### **New CSI.ini Format**
- The **csi.ini** file format has been **completely revised**.
- **Broadcast and Listen options** have been modified.
- Users should **reconfigure CSI devices from scratch**.

### **Performance Enhancements & Code Rewrite**
- Various **under-the-hood improvements** for better stability and efficiency.
- This is a **complete rewrite** of CSI.

---