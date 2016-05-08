## Current Status

* **master** Branch: Initial committed version
   - All Code Builds on github
   - server is published: completed. Check the [Home](https://github.com/Zaid-Safadi/DICOMcloud/wiki) wiki page for server endpoints URL.
   - Main Demo Url: [dicomwebdemo.azurewebsites.net](dicomwebdemo.azurewebsites.net)

* **fo-dicom-integration** Branch: This branch is for integrating the code with fo-dicom as the DICOM toolkit 
   - Replace ClearCanvas with fo-dicom: completed
   - Code builds and committed to branch: completed
   - Testing and fixing bugs: In Progress
   - Evaluation and Decisions: Pending


## Roadmap
Add required DICOM Web features 
Fix bugs
Integrate with existing Web Viewers: 
   1. [DWV](https://github.com/ivmartel/dwv): The WADO-URI endpoint can be loaded into this viewer to read and display DICOM images hosted by the server. Doesn't seem to support multi-frame images yet. 
You can copy this URL and load it into the live demo: https://dicomcloud.azurewebsites.net/api/wadouri?RequestType=wado&studyUID=1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013&seriesUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496&objectUID=1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650&contentType=application/dicom

   2. Other suggested viewers:???