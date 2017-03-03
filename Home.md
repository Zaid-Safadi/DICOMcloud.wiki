# Overview
DICOMcloud is a RESTful DICOM Web Server framework that is the first to implement WADO and DICOM Web Services without relying on a DICOM Network TCP communication. 

The server implementation is optimized for fast image query and retrieval in order to take full advantage of the DICOM Web standard part 18 and support browser based medical web viewers.

The server stores the DICOM datasets query metadata to a SQL database and can be configured to store the complete DICOM file to either a File system or Azure Blob Storage.

Current implemented Web Services:
 1. STOW –RS : Endpoint URL https://dicomcloud.azurewebsites.net/stowrs

 2. QIDO-RS  : https://dicomcloud.azurewebsites.net/qidors/  

Example: [qidors/studies?00200010=&00080020=&00100010=&00100020=](https://dicomcloud.azurewebsites.net/qidors/studies?00200010=&00080020=&00100010=&00100020=)

 3. WADO-RS  : https://dicomcloud.azurewebsites.net/wadors/

Retrieve Instance Metadata Example: [ wadors/studies/1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013/series/1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496/instances/1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650/metadata](https://dicomcloud.azurewebsites.net/wadors/studies/1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013/series/1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496/instances/1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650/metadata)

 4. WADO URI : https://dicomcloud.azurewebsites.net/api/wadouri

Retrieve Instance Example: [ /api/wadouri?RequestType=wado&studyUID=1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013&seriesUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496&objectUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650&contentType=application/dicom](https://dicomcloud.azurewebsites.net/api/wadouri?RequestType=wado&studyUID=1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013&seriesUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496&objectUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650&contentType=application/dicom)

**For detailed information about what features are supported in each service check the [DICOM Support](https://github.com/Zaid-Safadi/DICOMcloud/wiki/DICOM-Support) wiki page**
