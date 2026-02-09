Don't attempt to override mass.  Overriding mass causes center of mass information to be lost.

Change the MMGS, then for each part or assembly you wish to assign a mass to, go to Evaluate -> Mass Properties.
Copy the volume from Mass Properties
Get the mass of the part from the vendor

Calculate the density mass/volume in kg/m^3, eg:
6.05 lbs / 950654.05 cubic millimeters in kg / m^3 (in google)

Right click on the part (or the parts, if it's an assembly... you'll have to do deal with each subassembly separately, but can do all the parts in any one subassembly together), and click Edit Material.

If you don't already have a custom material library, create one (but locate the partdensity.sldmat and import it first if you can to save time and reuse what's already done.)

Create a new material, change the name to the part name and description, e.g., "REV-22-5145 Some part name".
Switch to appearance and uncheck the "apply appearance" checkbox (if you want, or maybe you want to alter the appearance here.)

Apply the material to all the parts in the assembly/part.

If you apply to too many parts at once I have found the appearance changes even when you don't want it to.  I'm not sure exactly what causes this behavior, but watch as you make changes to make sure appearances don't change when you don't want them too and immediately ctrl-z and try a smaller group until it works.

When you are done, recheck mass properties (you can check configure (?) and change the mass type to pounds if you wish, or revert back to IPS.  You need MMKG to see the volume in mm^3, because in^3 doesn't give good precision.) 