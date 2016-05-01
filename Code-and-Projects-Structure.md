# Code and Projects Structure

The code is written in C# and .NET 4.5 using Visual Studio 2015 and is built with a modular architecture supporting Dependency Injection pattern. To build the framework you should open the solution file DICOMcloud.sln at the root level of the repository (in order to get all NuGet packages to the right directory)

These projects are part of the framework:
 1. DICOMcloud.Core
This project contains foundational abstract and concrete classes for storage/IO and Messaging that is not related to DICOM.
 2. DICOMcloud.Core.Azure
This project is a concrete implementation for supporting I/O to Azure Blob Storage. The abstraction allows to easily configure the framework to work with either local or Azure storage.
 3. DICOMcloud.Dicom
This project provide customized DICOM services and helper classes that is not available in the referenced DICOM library. It is not intended to be a DICOM library itself (although it might if the need arise).
 4. DICOMclould.Dicom.DataAccess

5. DICOMcloud.Pacs
5. DICOMcloud.Wado.Models
6. DICOMclould.Wado.Core
7. DICOMclould.Wado