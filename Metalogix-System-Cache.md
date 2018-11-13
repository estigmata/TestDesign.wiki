# Function List

![Metalogix Function List](https://github.com/estigmata/TestDesign/blob/master/MetalogixFunctionList.jpg)

# HLTC's

## Glossary
* **SCEP** System Cache Endpoint
* **AS** Adapter Settings
* **UNC** Universal Naming Convention
* **NG** Negative

1. < Edit SCEP > Verify, Name field text is disable for edit.
2. < Edit SCEP > If dropdown box "Folder Content in BLOB Store" is with "No" value selected, verify "Folder Scheme" dropdown box will be disable.
3. < Edit SCEP > If dropdown box "Folder Content in BLOB Store" is with "Yes" value selected, verify "Folder Scheme" dropdown box will be enable.
4. < Edit SCEP AS> Verify the value path is an UNC path to a folder available on the network.
5. < Edit SCEP >< NG > Click on "Test Storage Settings" button, Verify the error message is displayed when path is invalid or not found.
6. < Edit SCEP > Click on "Test Storage Settings" button, Verify the success message is displayed when the connection string is valid.
7. < Edit SCEP > Verify "Encryption and Compression" fields are read only.
8. < Edit SCEP > Verify an error message is displayed when "Monitoring and Notification" fields are wrong values inserted.
9. < Edit SCEP > Click on "Delete" button, verify the app display info about "Affected Profiles".
10. < New SCEP > Verify, Name field text is read only.
11. < New SCEP >< NG > Click on "Test Storage Setting" button, with Path field empty, Verify the error message is displayed.
12. < New SCEP > Click on "Test Storage Setting" button, with Path field valid value, Verify the success message is displayed.
13. < New SCEP > If dropdown box "Folder Content in BLOB Store" is with "No" value selected, verify "Folder Scheme" dropdown box will be disable.
14. < New SCEP > If dropdown box "Folder Content in BLOB Store" is with "Yes" value selected, verify "Folder Scheme" dropdown box will be enable.
15. < New SCEP > If Encryption Method for content in BLOB Store is different from "none", verify Encryption key has been generated.
16. < New SCEP > Verify if "File System Adapter Guide" Documentation is displayed when clicked on "Adapter" Field help icon.
17. < New SCEP > When click on "Save" button, verify on "Storage Endpoints" page the "SYSTEM CACHE" is displayed.

