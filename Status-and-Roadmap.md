### Current Status

* **master** Branch: Initial committed version
   - Code Builds on github
   - server is published: completed. Check the [Home](https://github.com/Zaid-Safadi/DICOMcloud/wiki) wiki page for server endpoints URL.
   - Main Demo Url: [dicomweb.azurewebsites.net](dicomweb.azurewebsites.net)

* **fo-dicom-integration** Branch: This branch is for integrating the code with fo-dicom as the DICOM toolkit 
   - Replace ClearCanvas with fo-dicom: completed
   - Code builds and committed to branch: completed
   - Testing and fixing bugs: In Progress 
   - Evaluation: In-Progress - [Main Demo](http://dicomweb.azurewebsites.net/) is updated to select between both branches for testing


### Roadmap
* Add required DICOM Web features 
* Fix bugs
* Integrate with existing Web Viewers: 
   - [DWV](https://github.com/ivmartel/dwv): The WADO-URI endpoint can be loaded into this viewer to read and display DICOM images hosted by the server. Doesn't seem to support multi-frame images yet. 

>This URL will use the WADO-URI endpoint on DICOMcloud public server to load a DICOM image into the [DWV](https://github.com/ivmartel/dwv) viewer:
>[https://ivmartel.github.io/dwv/demo/stable/viewers/mobile/index.html?input=https%3A%2F%2Fdicomcloud.azurewebsites.net%2Fapi%2Fwadouri%3FRequestType%3Dwado%26studyUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013%26seriesUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496%26objectUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650%26contentType%3Dapplication%2Fdicom%0A](https://ivmartel.github.io/dwv/demo/stable/viewers/mobile/index.html?input=https%3A%2F%2Fdicomcloud.azurewebsites.net%2Fapi%2Fwadouri%3FRequestType%3Dwado%26studyUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605254326500000013%26seriesUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605275193700000496%26objectUID%3D1.3.12.2.1107.5.1.4.80111.30000014050605275193700000650%26contentType%3Dapplication%2Fdicom%0A)

   - Other suggested viewers:???