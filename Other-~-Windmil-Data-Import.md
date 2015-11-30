Data from Milsoft's engineering analysis program [Windmil®](http://www.milsoft.com/utility-solutions/upgrades/milsoft-engineering-analysis-ea-windmil®) can be imported to the OMF. Below are the steps needed to do this.

### ASCII Format

To upload directly to [OMF.coop](https://www.omf.coop/):

1. In Windmil, in the "Work Environment" tab on the left side of the screen, make sure only one circuit is checked.
2. Select the File > Export... menu option.
3. Choose "Standard ASCII" and click next.
4. Make sure only two boxes are checked: "Circuit Elements (.STD)" and "Equipment Data (.SEQ)" and click next.
5. For the export options, make sure impedance lengths are in "Feet", and for the check boxes, make sure only one is checked: "Export the GUID of each elements (allows tighter integration)" and click next.
6. For Scope of export, make sure the scope is "Enabled circuits only".
7. Note the export destination and click finish.
8. The resulting .seq and .std files can be uploaded to OMF.coop.

### Native Format

If you'd like to share a copy of the native Windmil data format instead:

1. In Windmil, the menu option File > View Model Info... will show where the model data is stored.
2. Zip up and share the .wm and eqdb folders.
3. If you’d prefer to send just one circuit instead of the full system, copy the .wm folder first, open that copy in Windmil, and delete anything you wouldn’t like to share. The eqdb should not be modified.