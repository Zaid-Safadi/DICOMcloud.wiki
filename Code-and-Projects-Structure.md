# Code and Projects Structure

The code is written in C# and .NET 4.5 using Visual Studio 2015 and is built with a modular architecture supporting Dependency Injection pattern. To build the framework you should open the solution file DICOMcloud.sln at the root level of the repository (in order to get all NuGet packages to the right directory)

These projects are part of the framework:
1. DICOMcloud.Core
This project contains foundation classes such as storage/IO, Messaging that is not related to DICOM.
2. DICOMcloud.Core.Azure
3. DICOMcloud.Dicom
4. DICOMclould.Dicom.DataAccess
5. DICOMcloud.Pacs
5. DICOMcloud.Wado.Models
6. DICOMclould.Wado.Core
7. DICOMclould.Wado