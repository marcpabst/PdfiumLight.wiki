## `NativeMethods`

```csharp
public static class PdfiumLight.NativeMethods

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | GM_ADVANCED |  | 
| `Int32` | LOGPIXELSX |  | 
| `Int32` | LOGPIXELSY |  | 
| `UInt32` | MWT_LEFTMULTIPLY |  | 
| `Int32` | SB_BOTTOM |  | 
| `Int32` | SB_ENDSCROLL |  | 
| `Int32` | SB_HORZ |  | 
| `Int32` | SB_LEFT |  | 
| `Int32` | SB_LINEDOWN |  | 
| `Int32` | SB_LINELEFT |  | 
| `Int32` | SB_LINERIGHT |  | 
| `Int32` | SB_LINEUP |  | 
| `Int32` | SB_PAGEDOWN |  | 
| `Int32` | SB_PAGELEFT |  | 
| `Int32` | SB_PAGERIGHT |  | 
| `Int32` | SB_PAGEUP |  | 
| `Int32` | SB_RIGHT |  | 
| `Int32` | SB_THUMBPOSITION |  | 
| `Int32` | SB_THUMBTRACK |  | 
| `Int32` | SB_TOP |  | 
| `Int32` | SB_VERT |  | 
| `Int32` | SIF_ALL |  | 
| `Int32` | SIF_PAGE |  | 
| `Int32` | SIF_POS |  | 
| `Int32` | SIF_RANGE |  | 
| `Int32` | SIF_TRACKPOS |  | 
| `UInt32` | SW_ERASE |  | 
| `UInt32` | SW_INVALIDATE |  | 
| `UInt32` | SW_SCROLLCHILDREN |  | 
| `UInt32` | SW_SMOOTHSCROLL |  | 
| `Int32` | WM_HSCROLL |  | 
| `Int32` | WM_MOUSEWHEEL |  | 
| `Int32` | WM_SETCURSOR |  | 
| `Int32` | WM_VSCROLL |  | 
| `Int32` | WS_HSCROLL |  | 
| `Int32` | WS_VSCROLL |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CloseHandle(`IntPtr` hObject) |  | 
| `IntPtr` | CreateCompatibleBitmap(`IntPtr` hdc, `Int32` nWidth, `Int32` nHeight) |  | 
| `IntPtr` | CreateCompatibleDC(`IntPtr` hdc) |  | 
| `MemoryMappedHandle` | CreateFileMapping(`SafeHandle` hFile, `IntPtr` lpFileMappingAttributes, `FileMapProtection` flProtect, `UInt32` dwMaximumSizeHigh, `UInt32` dwMaximumSizeLow, `String` lpName) |  | 
| `IntPtr` | CreateSolidBrush(`Int32` crColor) |  | 
| `Boolean` | DeleteObject(`IntPtr` hObject) |  | 
| `void` | FORM_DoDocumentAAction(`IntPtr` hHandle, `FPDFDOC_AACTION` aaType) |  | 
| `void` | FORM_DoDocumentJSAction(`IntPtr` hHandle) |  | 
| `void` | FORM_DoDocumentOpenAction(`IntPtr` hHandle) |  | 
| `void` | FORM_DoPageAAction(`IntPtr` page, `IntPtr` _form, `FPDFPAGE_AACTION` fPDFPAGE_AACTION) |  | 
| `void` | FORM_OnAfterLoadPage(`IntPtr` page, `IntPtr` _form) |  | 
| `void` | FORM_OnBeforeClosePage(`IntPtr` page, `IntPtr` _form) |  | 
| `UInt32` | FPDF_ActionGetType(`IntPtr` action) |  | 
| `void` | FPDF_AddRef() |  | 
| `IntPtr` | FPDF_BookmarkGetAction(`IntPtr` bookmark) |  | 
| `IntPtr` | FPDF_BookmarkGetDest(`IntPtr` document, `IntPtr` bookmark) |  | 
| `IntPtr` | FPDF_BookmarkGetFirstChild(`IntPtr` document, `IntPtr` bookmark) |  | 
| `IntPtr` | FPDF_BookmarkGetNextSibling(`IntPtr` document, `IntPtr` bookmark) |  | 
| `UInt32` | FPDF_BookmarkGetTitle(`IntPtr` bookmark, `Byte[]` buffer, `UInt32` buflen) |  | 
| `void` | FPDF_CloseDocument(`IntPtr` document) |  | 
| `void` | FPDF_ClosePage(`IntPtr` page) |  | 
| `void` | FPDF_DeviceToPage(`IntPtr` page, `Int32` start_x, `Int32` start_y, `Int32` size_x, `Int32` size_y, `Int32` rotate, `Int32` device_x, `Int32` device_y, `Double&` page_x, `Double&` page_y) |  | 
| `void` | FPDF_FFLDraw(`IntPtr` form, `IntPtr` bitmap, `IntPtr` page, `Int32` start_x, `Int32` start_y, `Int32` size_x, `Int32` size_y, `Int32` rotate, `FPDF` flags) |  | 
| `UInt32` | FPDF_GetDocPermissions(`IntPtr` document) |  | 
| `FPDF_ERR` | FPDF_GetLastError() |  | 
| `UInt32` | FPDF_GetMetaText(`IntPtr` document, `String` tag, `Byte[]` buffer, `UInt32` buflen) |  | 
| `Int32` | FPDF_GetPageCount(`IntPtr` document) |  | 
| `Double` | FPDF_GetPageHeight(`IntPtr` page) |  | 
| `Int32` | FPDF_GetPageSizeByIndex(`IntPtr` document, `Int32` page_index, `Double&` width, `Double&` height) |  | 
| `Double` | FPDF_GetPageWidth(`IntPtr` page) |  | 
| `IntPtr` | FPDF_LoadCustomDocument(`Stream` input, `String` password, `Int32` id) | Opens a document using a .NET Stream. Allows opening huge  PDFs without loading them into memory first. | 
| `IntPtr` | FPDF_LoadMemDocument(`SafeHandle` data_buf, `Int32` size, `String` password) |  | 
| `IntPtr` | FPDF_LoadMemDocument(`Byte[]` data_buf, `Int32` size, `String` password) |  | 
| `IntPtr` | FPDF_LoadPage(`IntPtr` document, `Int32` page_index) |  | 
| `void` | FPDF_PageToDevice(`IntPtr` page, `Int32` start_x, `Int32` start_y, `Int32` size_x, `Int32` size_y, `Int32` rotate, `Double` page_x, `Double` page_y, `Int32&` device_x, `Int32&` device_y) |  | 
| `void` | FPDF_Release() |  | 
| `void` | FPDF_RenderPage(`IntPtr` dc, `IntPtr` page, `Int32` start_x, `Int32` start_y, `Int32` size_x, `Int32` size_y, `Int32` rotate, `FPDF` flags) |  | 
| `void` | FPDF_RenderPageBitmap(`IntPtr` bitmapHandle, `IntPtr` page, `Int32` start_x, `Int32` start_y, `Int32` size_x, `Int32` size_y, `Int32` rotate, `FPDF` flags) |  | 
| `Boolean` | FPDF_SaveAsCopy(`IntPtr` doc, `Stream` output, `FPDF_SAVE_FLAGS` flags) |  | 
| `Boolean` | FPDF_SaveWithVersion(`IntPtr` doc, `Stream` output, `FPDF_SAVE_FLAGS` flags, `Int32` fileVersion) |  | 
| `void` | FPDF_SetFormFieldHighlightAlpha(`IntPtr` hHandle, `Byte` alpha) |  | 
| `void` | FPDF_SetFormFieldHighlightColor(`IntPtr` hHandle, `Int32` fieldType, `UInt32` color) |  | 
| `UInt32` | FPDFAction_GetURIPath(`IntPtr` document, `IntPtr` action, `StringBuilder` buffer, `UInt32` buflen) |  | 
| `IntPtr` | FPDFBitmap_CreateEx(`Int32` width, `Int32` height, `Int32` format, `IntPtr` first_scan, `Int32` stride) |  | 
| `IntPtr` | FPDFBitmap_Destroy(`IntPtr` bitmapHandle) |  | 
| `void` | FPDFBitmap_FillRect(`IntPtr` bitmapHandle, `Int32` left, `Int32` top, `Int32` width, `Int32` height, `UInt32` color) |  | 
| `UInt32` | FPDFDest_GetPageIndex(`IntPtr` document, `IntPtr` dest) |  | 
| `void` | FPDFDOC_ExitFormFillEnvironment(`IntPtr` hHandle) |  | 
| `IntPtr` | FPDFDOC_InitFormFillEnvironment(`IntPtr` document, `FPDF_FORMFILLINFO` formInfo) |  | 
| `Boolean` | FPDFLink_Enumerate(`IntPtr` page, `Int32&` startPos, `IntPtr&` linkAnnot) |  | 
| `IntPtr` | FPDFLink_GetAction(`IntPtr` link) |  | 
| `Boolean` | FPDFLink_GetAnnotRect(`IntPtr` linkAnnot, `FS_RECTF` rect) |  | 
| `IntPtr` | FPDFLink_GetDest(`IntPtr` document, `IntPtr` link) |  | 
| `void` | FPDFPage_Delete(`IntPtr` doc, `Int32` page) |  | 
| `Boolean` | FPDFPage_GenerateContent(`IntPtr` page) |  | 
| `void` | FPDFPage_SetCropBox(`IntPtr` page_object, `Single` left, `Single` bottom, `Single` right, `Single` top) |  | 
| `void` | FPDFPage_SetRotation(`IntPtr` page, `PdfRotation` rotation) |  | 
| `void` | FPDFPageObj_AddClip(`IntPtr` page_object, `IntPtr` path_object, `Int32` type) |  | 
| `IntPtr` | FPDFPageObj_NewPathObj() |  | 
| `IntPtr` | FPDFPathObj_GetPath(`IntPtr` path_object) |  | 
| `void` | FPDFPathObj_InsertPoint(`IntPtr` path_object, `Double` x, `Double` y, `Int32` flag) |  | 
| `void` | FPDFText_ClosePage(`IntPtr` text_page) |  | 
| `Int32` | FPDFText_CountChars(`IntPtr` page) |  | 
| `Int32` | FPDFText_CountRects(`IntPtr` text_page, `Int32` start_index, `Int32` count) |  | 
| `void` | FPDFText_FindClose(`IntPtr` handle) |  | 
| `Boolean` | FPDFText_FindNext(`IntPtr` handle) |  | 
| `IntPtr` | FPDFText_FindStart(`IntPtr` page, `Byte[]` findWhat, `FPDF_SEARCH_FLAGS` flags, `Int32` start_index) |  | 
| `void` | FPDFText_GetCharBox(`IntPtr` page, `Int32` index, `Double&` left, `Double&` right, `Double&` bottom, `Double&` top) |  | 
| `Int32` | FPDFText_GetCharIndexAtPos(`IntPtr` page, `Double` x, `Double` y, `Double` x_tolerance, `Double` y_tolerance) |  | 
| `void` | FPDFText_GetRect(`IntPtr` text_page, `Int32` rect_index, `Double&` left, `Double&` top, `Double&` right, `Double&` bottom) |  | 
| `Int32` | FPDFText_GetSchCount(`IntPtr` handle) |  | 
| `Int32` | FPDFText_GetSchResultIndex(`IntPtr` handle) |  | 
| `Int32` | FPDFText_GetText(`IntPtr` page, `Int32` start_index, `Int32` count, `Byte[]` result) |  | 
| `IntPtr` | FPDFText_LoadPage(`IntPtr` page) |  | 
| `IntPtr` | GetDC(`IntPtr` hWnd) |  | 
| `Int32` | GetDeviceCaps(`IntPtr` hdc, `Int32` nIndex) |  | 
| `Boolean` | GetScrollInfo(`HandleRef` hwnd, `Int32` fnBar, `SCROLLINFO` lpsi) |  | 
| `MappedViewHandle` | MapViewOfFile(`SafeHandle` hFileMappingObject, `FileMapAccess` dwDesiredAccess, `UInt32` dwFileOffsetHigh, `UInt32` dwFileOffsetLow, `UInt32` dwNumberOfBytesToMap) |  | 
| `Boolean` | ModifyWorldTransform(`IntPtr` hdc, `XFORM&` lpXform, `UInt32` iMode) |  | 
| `Boolean` | Rectangle(`IntPtr` hdc, `Int32` nLeftRect, `Int32` nTopRect, `Int32` nRightRect, `Int32` nBottomRect) |  | 
| `Int32` | ScrollWindowEx(`IntPtr` hWnd, `Int32` dx, `Int32` dy, `RECT` prcScroll, `RECT` prcClip, `IntPtr` hrgnUpdate, `IntPtr` prcUpdate, `UInt32` flags) |  | 
| `Int32` | ScrollWindowEx(`IntPtr` hWnd, `Int32` dx, `Int32` dy, `IntPtr` prcScroll, `IntPtr` prcClip, `IntPtr` hrgnUpdate, `IntPtr` prcUpdate, `UInt32` flags) |  | 
| `Int32` | ScrollWindowEx(`HandleRef` hWnd, `Int32` dx, `Int32` dy, `IntPtr` prcScroll, `RECT&` prcClip, `IntPtr` hrgnUpdate, `RECT&` prcUpdate, `UInt32` flags) |  | 
| `IntPtr` | SelectObject(`IntPtr` hdc, `IntPtr` hgdiobj) |  | 
| `UIntPtr` | SendMessage(`IntPtr` handle, `Int32` message, `IntPtr` wParam, `IntPtr` lParam) |  | 
| `Int32` | SetGraphicsMode(`IntPtr` hdc, `Int32` iMode) |  | 
| `Int32` | SetScrollInfo(`HandleRef` hwnd, `Int32` fnBar, `SCROLLINFO` lpsi, `Boolean` fRedraw) |  | 
| `Boolean` | SetViewportOrgEx(`IntPtr` hdc, `Int32` X, `Int32` Y, `POINT&` lpPoint) |  | 
| `Boolean` | UnmapViewOfFile(`IntPtr` lpBaseAddress) |  | 
| `IntPtr` | WindowFromPoint(`Point` pt) |  | 


## `PdfBookmark`

```csharp
public class PdfiumLight.PdfBookmark

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PdfBookmarkCollection` | Children |  | 
| `Int32` | PageIndex |  | 
| `String` | Title |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `PdfBookmarkCollection`

```csharp
public class PdfiumLight.PdfBookmarkCollection
    : Collection<PdfBookmark>, IList<PdfBookmark>, ICollection<PdfBookmark>, IEnumerable<PdfBookmark>, IEnumerable, IList, ICollection, IReadOnlyList<PdfBookmark>, IReadOnlyCollection<PdfBookmark>

```

## `PdfDocument`

Represents a PDF document.
```csharp
public class PdfiumLight.PdfDocument
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PdfBookmarkCollection` | Bookmarks | The Bookmarks of this PDF document. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `PdfInformation` | GetInformation() | Dtailed meta informations from the PDF document | 
| `Nullable<DateTime>` | GetMetaTextAsDate(`String` tag) |  | 
| `PdfPage` | GetPage(`Int32` page) | This method will load and return the sepecific page | 
| `List<SizeF>` | GetPageSize() | This method returns the dimension of the pages in this document without loading them into memory first | 
| `SizeF` | GetPageSize(`Int32` pageNumber) | This method returns the dimension of the pages in this document without loading them into memory first | 
| `void` | LoadDocument(`IntPtr` document) |  | 
| `Int32` | PageCount() | Returns the page count of the document. This will call a native Pdfium function. | 
| `void` | Save(`Stream` stream) |  | 


## `PdfError`

```csharp
public enum PdfiumLight.PdfError
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Success |  | 
| `1` | Unknown |  | 
| `2` | CannotOpenFile |  | 
| `3` | InvalidFormat |  | 
| `4` | PasswordProtected |  | 
| `5` | UnsupportedSecurityScheme |  | 
| `6` | PageNotFound |  | 


## `PdfException`

```csharp
public class PdfiumLight.PdfException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PdfError` | Error |  | 


## `PdfInformation`

Contains text from metadata of the document.
```csharp
public class PdfiumLight.PdfInformation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Author |  | 
| `Nullable<DateTime>` | CreationDate |  | 
| `String` | Creator |  | 
| `String` | Keywords |  | 
| `Nullable<DateTime>` | ModificationDate |  | 
| `String` | Producer |  | 
| `String` | Subject |  | 
| `String` | Title |  | 


## `PdfPage`

Represents a page of a PDF document.
```csharp
public class PdfiumLight.PdfPage
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Height | Height of th page in pt | 
| `IntPtr` | Page | Handle to the page. | 
| `Int32` | PageNumber | The index og this page in the document | 
| `IntPtr` | TextPage | Handle to the text page | 
| `Double` | Width | Width of the page in pt | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Dispose | 
| `Int32` | GetCharIndexAtPos(`Double` x, `Double` y, `Double` tol = 12) | Gets the index of the character at the provided position | 
| `String` | GetPdfText() |  | 
| `String` | GetPdfText(`Int32` offset, `Int32` length) |  | 
| `IList<PdfRectangle>` | GetTextBounds(`Int32` startIndex, `Int32` length) | Get the bounds of the text (specified by index and length) from the page. | 
| `PointF` | PointToPdf(`Point` point, `Int32` renderWidth, `Int32` renderHeight) | Transforms a Point in device coordinates to PDF coordinates. | 
| `Rectangle` | RectangleFromPdf(`RectangleF` rect, `Int32` renderWidth, `Int32` renderHeight) | Transforms a Rectangle in PDF coordinates to device coordinates.  Will also make sure to return a Rectangle with positive height and width. | 
| `RectangleF` | RectangleToPdf(`Rectangle` rect, `Int32` renderWidth, `Int32` renderHeight) | Transforms a Rectangle in device coordinates to PDF coordinates.  Will also make sure to return a Rectangle with positive height and width. | 
| `Image` | Render(`Int32` width, `Int32` height, `Single` dpiX, `Single` dpiY, `PdfRotation` rotate, `PdfRenderFlags` flags) | Renders the page. | 
| `void` | RotatePage(`PdfRotation` rotation) | Rotates the page. | 


## `PdfPageLink`

Describes a link on a page.
```csharp
public class PdfiumLight.PdfPageLink

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RectangleF` | Bounds | The location of the link. | 
| `Nullable<Int32>` | TargetPage | The target of the link. | 
| `String` | Uri | The target URI of the link. | 


## `PdfPageLinks`

Describes all links on a page.
```csharp
public class PdfiumLight.PdfPageLinks

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IList<PdfPageLink>` | Links | All links of the page. | 


## `PdfPoint`

```csharp
public struct PdfiumLight.PdfPoint
    : IEquatable<PdfPoint>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsValid |  | 
| `PointF` | Location |  | 
| `Int32` | Page |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`PdfPoint` other) |  | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `PdfPoint` | Empty |  | 


## `PdfRectangle`

```csharp
public struct PdfiumLight.PdfRectangle
    : IEquatable<PdfRectangle>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RectangleF` | Bounds |  | 
| `Boolean` | IsValid |  | 
| `Int32` | Page |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`PdfRectangle` other) |  | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `PdfRectangle` | Empty |  | 


## `PdfRenderFlags`

Flags that influence the page rendering process.
```csharp
public enum PdfiumLight.PdfRenderFlags
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | No flags. | 
| `1` | Annotations | Set if annotations are to be rendered. | 
| `2` | LcdText | Set if using text rendering optimized for LCD display. | 
| `4` | NoNativeText | Don't use the native text output available on some platforms. | 
| `8` | Grayscale | Grayscale output. | 
| `512` | LimitImageCacheSize | Limit image cache size. | 
| `1024` | ForceHalftone | Always use halftone for image stretching. | 
| `2048` | ForPrinting | Render for printing. | 
| `4096` | Transparent | Render with a transparent background. | 
| `8192` | CorrectFromDpi | Correct height/width for DPI. | 


## `PdfRotation`

Specifies the rotation of pages shown in the PDF renderer.
```csharp
public enum PdfiumLight.PdfRotation
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Rotate0 | Rotates the output 0 degrees. | 
| `1` | Rotate90 | Rotates the output 90 degrees. | 
| `2` | Rotate180 | Rotates the output 180 degrees. | 
| `3` | Rotate270 | Rotates the output 270 degrees. | 


## `PdfTextSpan`

```csharp
public struct PdfiumLight.PdfTextSpan
    : IEquatable<PdfTextSpan>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Length |  | 
| `Int32` | Offset |  | 
| `Int32` | Page |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`PdfTextSpan` other) |  | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 


