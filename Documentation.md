# PdfiumViewer #

#### Method PdfiumLight.NativeMethods.FPDF_LoadCustomDocument(System.IO.Stream,System.String,System.Int32)

 Opens a document using a .NET Stream. Allows opening huge PDFs without loading them into memory first. 

|Name | Description |
|-----|------|
|input: |The input Stream. Don't dispose prior to closing the pdf.|
|password: |Password, if the PDF is protected. Can be null.|
|id: |Retrieves an IntPtr to the COM object for the Stream. The caller must release this with Marshal.Release prior to Disposing the Stream.|
**Returns**: An IntPtr to the FPDF_DOCUMENT object.



---
## Type PdfiumLight.PdfDocument

 AAA 



---
#### Method PdfiumLight.PdfDocument.#ctor(System.String,System.String)

 Initializes a new instance of PdfDocument 

|Name | Description |
|-----|------|
|path: |The path to the PDF-file|
|password: |Password to decrypt PDF|


---
#### Method PdfiumLight.PdfDocument.#ctor(System.IO.Stream,System.String)

 Initializes a new instance of PdfDocument 

|Name | Description |
|-----|------|
|stream: |Stream of PDF|
|password: |Password to decrypt PDF|


---
#### Method PdfiumLight.PdfDocument.PageCount

 Returns the page count of the document. This will call a native Pdfium function. 

**Returns**: 



---
#### Method PdfiumLight.PdfPage.RotatePage(PdfiumLight.PdfRotation)

 Rotate the page. 

|Name | Description |
|-----|------|
|rotation: |Specify the rotation.|


---
#### Method PdfiumLight.PdfPage.GetTextBounds(System.Int32,System.Int32)

 Get the bounds of the specified text on the page. 

|Name | Description |
|-----|------|
|index: ||
|matchLength: ||
**Returns**: 



---
#### Method PdfiumLight.PdfPage.RectangleFromPdf(System.Drawing.RectangleF,System.Int32,System.Int32)

 Transforms a Rectangle in PDF coordinates to device coordinates. Will also make sure to return a Rectangle with positive height and width. 

|Name | Description |
|-----|------|
|rect: |The rect in PDF coordinates|
|renderWidth: |Render with of the page|
|renderHeight: |Render height of the page|
**Returns**: The transformed Rectangle



---
## Type PdfiumLight.PdfInformation

 Contains text from metadata of the document. 



---
## Type PdfiumLight.PdfPageLink

 Describes a link on a page. 



---
#### Property PdfiumLight.PdfPageLink.Bounds

 The location of the link. 



---
#### Property PdfiumLight.PdfPageLink.TargetPage

 The target of the link. 



---
#### Property PdfiumLight.PdfPageLink.Uri

 The target URI of the link. 



---
#### Method PdfiumLight.PdfPageLink.#ctor(System.Drawing.RectangleF,System.Nullable{System.Int32},System.String)

 Creates a new instance of the PdfPageLink class. 

|Name | Description |
|-----|------|
|bounds: |The location of the link|
|targetPage: |The target page of the link|
|uri: |The target URI of the link|


---
## Type PdfiumLight.PdfPageLinks

 Describes all links on a page. 



---
#### Property PdfiumLight.PdfPageLinks.Links

 All links of the page. 



---
#### Method PdfiumLight.PdfPageLinks.#ctor(System.Collections.Generic.IList{PdfiumLight.PdfPageLink})

 Creates a new instance of the PdfPageLinks class. 

|Name | Description |
|-----|------|
|links: |The links on the PDF page.|


---
## Type PdfiumLight.PdfRenderFlags

 Flags that influence the page rendering process. 



---
#### Field PdfiumLight.PdfRenderFlags.None

 No flags. 



---
#### Field PdfiumLight.PdfRenderFlags.ForPrinting

 Render for printing. 



---
#### Field PdfiumLight.PdfRenderFlags.Annotations

 Set if annotations are to be rendered. 



---
#### Field PdfiumLight.PdfRenderFlags.LcdText

 Set if using text rendering optimized for LCD display. 



---
#### Field PdfiumLight.PdfRenderFlags.NoNativeText

 Don't use the native text output available on some platforms. 



---
#### Field PdfiumLight.PdfRenderFlags.Grayscale

 Grayscale output. 



---
#### Field PdfiumLight.PdfRenderFlags.LimitImageCacheSize

 Limit image cache size. 



---
#### Field PdfiumLight.PdfRenderFlags.ForceHalftone

 Always use halftone for image stretching. 



---
#### Field PdfiumLight.PdfRenderFlags.Transparent

 Render with a transparent background. 



---
#### Field PdfiumLight.PdfRenderFlags.CorrectFromDpi

 Correct height/width for DPI. 



---
## Type PdfiumLight.PdfRotation

 Specifies the rotation of pages shown in the PDF renderer. 



---
#### Field PdfiumLight.PdfRotation.Rotate0

 Rotates the output 0 degrees. 



---
#### Field PdfiumLight.PdfRotation.Rotate90

 Rotates the output 90 degrees. 



---
#### Field PdfiumLight.PdfRotation.Rotate180

 Rotates the output 180 degrees. 



---
#### Field PdfiumLight.PdfRotation.Rotate270

 Rotates the output 270 degrees. 



---


