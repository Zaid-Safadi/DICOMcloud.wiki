Detailed DICOM support will be tracked here on this page:

A detailed endpoints URLs with parameters can be viewed here:
[https://dicomcloud.azurewebsites.net/help/](https://dicomcloud.azurewebsites.net/help/)

# QIDO-RS
|Feature   |  Support | Notes  |
|----------|----------|-------|
| application/dicom+xml  | Y  |  |
| application/json       | Y  | |
| Studies                | Y  |
| Series                 | Y  |
| Instances              | Y  |
| relational query       | ~  |
| fuzzy matching| Y | Always supported |
| ranges | Y | |  |
| includefield | Y | |
| sequences | Y | |
| limit | N | |
| offset | N | |
| dicomKeyword group element | N | |
| dicomKeyword name | N | |
| TimezoneOffsetFromUTC | N | |

# WADO-RS

| Feature | Support | Notes |
|---------|---------|-------|
| application/dicom+xml | Y | |
| application/json | Y | |
| transfer-syntax | N | |
| Retrieve Study | Y | |
| Retrieve Series | Y | |
| Retrieve Instance | Y | |
| Retreive Frames | Y | |
| Retrieve Bulkdata | Partial | Image data only. Original format |
| Retrieve Metadata | Y | |

# STOW-RS
| Feature | Support | Notes |
|---------|---------|-------|
| application/dicom | Y | |
| application/dicom+xml | Partial | Only for return type.
| application/json | Partial | Only for return type. |
| Multi-Part store | Y | can process multiple instances in single request

# WADO-URI
| Feature | Support | Notes |
|---------|---------|-------|
| application/dicom | Y | |
| Frame Number | Y | |
| Charset | N | |
| Anonymize | N | |
| Transfer Syntax | N | return same as stored. |
| Charset | N | |
| Annotation | N | |
| Rows | N | N | |
| Columns | N |  |
| Region | N |  |
| Windows Center | N |  |
| Window Width | N |  |
| Image Quality | N | |
| Presentation UID | N | |
| Presentation Series UID | N | |

