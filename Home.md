# Overview
DICOMcloud is a RESTful DICOM Web Server framework that is the first to implement WADO and DICOM Web Services without relying on a DICOM Network TCP communication. 

The server implementation is optimized for fast image query and retrieval in order to take full advantage of the DICOM Web standard part 18 and support browser based medical web viewers.

The server stores the DICOM datasets query metadata to a SQL database and can be configured to store the complete DICOM file to either a File system or Azure Blob Storage.

Current implemented Web Services:
 1. STOW –RS : https://dicomcloud.azurewebsites.net/stowrs
 2. QIDO-RS  : https://dicomcloud.azurewebsites.net/qidors
 3. WADO-RS  : https://dicomcloud.azurewebsites.net/wadors
 4. WADO URI : https://dicomcloud.azurewebsites.net/api/wadouri

**For detailed information about what features are supported in each service check the [DICOM Support](https://github.com/Zaid-Safadi/DICOMcloud/wiki/DICOM-Support) wiki page**




