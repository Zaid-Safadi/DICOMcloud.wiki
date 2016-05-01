Detailed DICOM support will be tracked here on this page:

# QIDO-RS
|Feature   |  Support | Notes  |
|----------|----------|-------|
| application/dicom+xml  | Y  |   |
| application/json       | Y  |   |
| Studies                | Y  |
| Series                 | Y  |
| Instances              | Y  |
| relational query       | ~  |
| fuzzy matching| ~ | |
| ranges | Y | |
| includefield | Y |
| sequences | Y |
| limit | N |
| offset | N |
| dicomKeyword group element | N |
| dicomKeyword name | N |
| TimezoneOffsetFromUTC | N |

# WADO-RS

| Feature | Support | Notes |
|---------|---------|-------|
| application/dicom+xml | Y | |
| application/json | Y | |
| transfer-syntax | N | Coming soon... |
| Retrieve Study | Y | |
| Retrieve Series | Y | |
| Retrieve Instance | Y | |
| Retreive Frames | Y | |
| Retrieve Bulkdata | Y | Image data only for now |
| Retrieve Metadata | Y | |

# STOW-RS
| Feature | Support | Notes |
|---------|---------|-------|
| application/dicom | Y | |
| application/dicom+xml | Partial | Only for return type.
| application/json | Partial | Only for return type. |
| Multi-Part store | Y | can process multiple instances in single request

