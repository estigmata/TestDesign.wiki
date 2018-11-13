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
3. < Edit SCEP AS> Verify the value path is an UNC path to a folder available on the network.
4. < Edit SCEP > < NG > Click on "Test Storage Settings" button, Verify the error is displayed when network path is invalid or not found.
5. < Edit SCEP > Click on "Test Storage Settings" button, Verify the success message is displayed when the connection string is valid.
6. < Edit SCEP > Verify "Encryption and Compression" fields are read only.
7. < Edit SCEP > Verify an error message is displayed when "Monitoring and Notification" fields are wrong values inserted.
8. < Edit SCEP > Click on "Delete" button, verify the app display info about "Affected Profiles".

