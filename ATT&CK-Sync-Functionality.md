[ATT&CK Sync](https://center-for-threat-informed-defense.github.io/attack-sync/) has been integrated into the Mappings Editor, allowing you to streamline the updating of your mappings. ATT&CK Sync still supports [generating mapping files](https://github.com/center-for-threat-informed-defense/attack-sync/wiki/Case-Study:-NIST-800-53-Mappings) for a more detailed changelog, but now the Editor will show changes to Techniques and Mitigations for all mappings objects. This should streamline the mappings update process and lower the cognitive load for adopting a new ATT&CK Version

# Update Mappings to a Newer Version of ATT&CK

## 1. Open Mappings File in Editor
Open the Mappings Editor, navigate to `File > Open Mapping File...`, and select the file that you want to work on.

## 2. Select a New ATT&CK Version
Navigate to `File > Upgrade ATT&CK Version`. You'll see that the current ATT&CK Version your file is at is marked with a checkmark. Click on the version you want to update your mappings to.

<img width="470" height="303" alt="Screenshot 2025-11-03 at 11 39 29 AM" src="https://github.com/user-attachments/assets/7184d7ce-9c0d-4ad4-bccb-be1bd40aae6c" />

Once the new version has been selected, it might not look like much has changed on first glance. The bottom bar of the editor will display your new ATT&CK Version and the file menu will show a checkmark next to your new version. In order to finish updating though, you'll need to look through the mappings one by one.

If new ATT&CK Techniques have been added since the previous ATT&CK version, you'll want to create new mappings for those techniques. The Mappings Editor will only show changes to existing mappings. 

## 3. View the Mappings with Changes
All mappings that have changes associated with the new version of ATT&CK have their status automatically changed to "Version Change Detected" and have a triangle icon next to them alerting you to this. Once you click on the new ATT&CK version, the editor will automatically update the Status filter to show you the mappings affected by the version update. If you need to get back to this view at any time, you can either filter the mappings statuses to only show Version Change Detected or filter by validity to only display Invalid mappings. 

<img width="257" height="435" alt="Screenshot 2025-11-03 at 11 39 55 AM" src="https://github.com/user-attachments/assets/05477b61-3c03-44ba-bbd8-9e361e78189a" />

## 4. Verify Each Mapping
Go one by one through the mappings with changes and view the changes associated with each mapping. To view changes, select a mapping and open the Problem Pane. The Problem Pane will display differences in Technique Name, Technique Description, and Added/Removed Mitigations. If you are updating to a version lower than 18.0, the Editor will also display Added/Removed Detections. Because of the complete overhaul of Detections in ATT&CK v18, changes in detections are not visible in the Editor for ATT&CK Versions greater than 17. [ATT&CK Sync](https://center-for-threat-informed-defense.github.io/attack-sync/) will show a more detailed changelog and the [ATT&CK Website](https://attack.mitre.org/) will display detailed detection information for a Technique.

<img width="536" height="728" alt="Screenshot 2025-11-03 at 5 04 28 PM" src="https://github.com/user-attachments/assets/87b76eb5-52dc-4071-9fc6-b2e27fc04bcf" />


Update the mapping as needed to make sure the mapping is still valid for the updated technique.

### 4a. Update Mapping Status
If you're satisfied that the changes made to the ATT&CK Technique do not impact the validity of the mapping, move the mapping's status out of Version Change Detected. That will remove the invalid flag on the mapping.

## 5. Celebrate!
Once all your mappings are updated, your mappings file has successfully been updated to the new version of ATT&CK! Consider looking at ATT&CK Sync to find new techniques that have been added in the new version you've upgraded to to see if you can add any new mappings to those techniques. 