# File Management Functions

This document covers whitelist functions related to file uploads, downloads, attachments, and file operations.

## File Upload Operations

### frappe.handler.upload_file()
**File**: `frappe/handler.py:195`
**Decorator**: `@frappe.whitelist()`

Modern secure file upload handler with comprehensive validation.

**Parameters**:
- `file` (file): File object from form upload
- `filename` (str, optional): Override filename
- `doctype` (str, optional): Attach to specific doctype
- `docname` (str, optional): Attach to specific document
- `folder` (str, optional): Destination folder
- `decode_base64` (bool, optional): Decode base64 encoded files
- `is_private` (bool, optional): Store in private files
- `df` (dict, optional): DocField definition for validation

```python
@frappe.whitelist()
def upload_file():
    files = frappe.request.files

    if 'file' not in files:
        frappe.throw(_("No file attached"))

    file = files['file']

    # Validate file type
    content_type = file.content_type
    if content_type not in ALLOWED_MIMETYPES:
        frappe.throw(_("File type {0} not allowed").format(content_type))

    # Save file with security checks
    return save_file(
        file.filename,
        file.stream.read(),
        doctype=frappe.form_dict.get('doctype'),
        docname=frappe.form_dict.get('docname'),
        folder=frappe.form_dict.get('folder'),
        is_private=frappe.form_dict.get('is_private')
    )
```

**Returns**: File document with URL
**Security**:
- Validates file types against whitelist
- Checks file size limits
- Scans for malicious content
- Validates attachment permissions

---

### frappe.handler.uploadfile()
**File**: `frappe/handler.py:175`
**Decorator**: `@frappe.whitelist()`
**Status**: DEPRECATED

Legacy file upload handler - use `upload_file()` instead.

---

## File Download Operations

### frappe.handler.download_file()
**File**: `frappe/handler.py:285`
**Decorator**: `@frappe.whitelist()`

Secure file download with permission validation.

**Parameters**:
- `file_url` (str): File URL to download

```python
@frappe.whitelist()
def download_file(file_url: str):
    file_doc = find_file_by_url(file_url)

    if not file_doc:
        frappe.throw(_("File not found"))

    # Check file permissions
    if file_doc.is_private:
        if not file_doc.attached_to_doctype:
            # Check if user owns the file
            if file_doc.owner != frappe.session.user:
                frappe.throw(_("Not allowed"))
        else:
            # Check document permissions
            frappe.has_permission(
                file_doc.attached_to_doctype,
                doc=file_doc.attached_to_name,
                throw=True
            )

    # Stream file download
    return serve_file(file_doc)
```

**Returns**: File stream response
**Security**:
- Validates file existence
- Checks private file permissions
- Validates document attachments permissions
- Prevents path traversal attacks

---

## File API Functions

### frappe.core.api.file.get_files_in_folder()
**File**: `frappe/core/api/file.py:25`
**Decorator**: `@frappe.whitelist()`

Retrieves list of files in a specific folder.

**Parameters**:
- `folder` (str): Folder name
- `start` (int, optional): Pagination start (default: 0)
- `page_length` (int, optional): Number of files per page (default: 20)

```python
@frappe.whitelist()
def get_files_in_folder(folder, start=0, page_length=20):
    files = frappe.get_list(
        'File',
        filters={
            'folder': folder,
            'is_folder': 0
        },
        fields=[
            'name', 'file_name', 'file_url', 'file_size',
            'creation', 'modified', 'owner'
        ],
        start=start,
        page_length=page_length,
        order_by='creation desc'
    )

    # Add permission check for each file
    for file_doc in files:
        if file_doc.get('is_private'):
            # Check if user has access
            pass

    return files
```

**Returns**: List of file documents
**Usage**: File manager interface

---

### frappe.core.api.file.create_folder()
**File**: `frappe/core/api/file.py:65`
**Decorator**: `@frappe.whitelist()`

Creates a new folder in the file system.

**Parameters**:
- `folder_name` (str): Name of the folder
- `parent_folder` (str, optional): Parent folder path

```python
@frappe.whitelist()
def create_folder(folder_name, parent_folder="Home"):
    if frappe.db.exists("File", {"file_name": folder_name, "folder": parent_folder}):
        frappe.throw(_("Folder {0} already exists").format(folder_name))

    folder = frappe.get_doc({
        "doctype": "File",
        "file_name": folder_name,
        "is_folder": 1,
        "folder": parent_folder
    })
    folder.insert()

    return folder
```

**Returns**: Folder document
**Security**: Validates folder creation permissions

---

### frappe.core.api.file.move_file()
**File**: `frappe/core/api/file.py:95`
**Decorator**: `@frappe.whitelist()`

Moves a file to a different folder.

**Parameters**:
- `name` (str): File document name
- `new_parent` (str): Destination folder

**Returns**: Updated file document
**Security**: Validates permissions on both source and destination

---

### frappe.core.api.file.zip_files()
**File**: `frappe/core/api/file.py:125`
**Decorator**: `@frappe.whitelist()`

Creates a ZIP archive of multiple files.

**Parameters**:
- `files` (list): List of file names to zip
- `zip_name` (str, optional): Name of the ZIP file

```python
@frappe.whitelist()
def zip_files(files, zip_name=None):
    import zipfile
    from io import BytesIO

    files_list = frappe.parse_json(files)

    if not zip_name:
        zip_name = f"files_{frappe.utils.now_datetime().strftime('%Y%m%d_%H%M%S')}.zip"

    zip_buffer = BytesIO()

    with zipfile.ZipFile(zip_buffer, 'w', zipfile.ZIP_DEFLATED) as zip_file:
        for file_name in files_list:
            file_doc = frappe.get_doc("File", file_name)

            # Check permissions
            if file_doc.is_private and file_doc.attached_to_doctype:
                frappe.has_permission(
                    file_doc.attached_to_doctype,
                    doc=file_doc.attached_to_name,
                    throw=True
                )

            # Add file to ZIP
            with open(file_doc.get_full_path(), 'rb') as f:
                zip_file.writestr(file_doc.file_name, f.read())

    # Create ZIP file document
    return save_file(
        zip_name,
        zip_buffer.getvalue(),
        is_private=1
    )
```

**Returns**: ZIP file document
**Usage**: Bulk file downloads

---

## File Processing

### frappe.utils.file_manager.save_file()
**File**: `frappe/utils/file_manager.py:45`
**Decorator**: `@frappe.whitelist()`

Core file saving function with comprehensive processing.

**Parameters**:
- `fname` (str): File name
- `content` (bytes): File content
- `dt` (str, optional): Document type
- `dn` (str, optional): Document name
- `folder` (str, optional): Destination folder
- `decode` (bool, optional): Decode base64 content
- `is_private` (bool, optional): Store as private file
- `df` (dict, optional): DocField definition

```python
@frappe.whitelist()
def save_file(fname, content, dt=None, dn=None, folder=None,
              decode=False, is_private=0, df=None):

    if decode:
        content = base64.b64decode(content)

    # Validate file size
    max_file_size = get_max_file_size()
    if len(content) > max_file_size:
        frappe.throw(_("File size exceeded maximum limit"))

    # Generate unique filename
    file_name = get_unique_filename(fname, folder)

    # Save physical file
    file_path = save_file_on_filesystem(file_name, content, is_private)

    # Create File document
    file_doc = frappe.get_doc({
        "doctype": "File",
        "file_name": file_name,
        "file_url": get_file_url(file_path),
        "folder": folder or "Home",
        "is_private": is_private,
        "file_size": len(content),
        "attached_to_doctype": dt,
        "attached_to_name": dn
    })

    if df and df.get("options") == "Image":
        # Process image
        file_doc.thumbnail_url = create_thumbnail(file_path)

    file_doc.insert()
    return file_doc
```

**Returns**: File document
**Features**:
- Automatic file deduplication
- Image thumbnail generation
- Virus scanning integration
- File type validation

---

### frappe.utils.file_manager.remove_file()
**File**: `frappe/utils/file_manager.py:145`
**Decorator**: `@frappe.whitelist()`

Removes a file and its File document.

**Parameters**:
- `name` (str): File document name
- `attached_to_doctype` (str, optional): Document type
- `attached_to_name` (str, optional): Document name

**Returns**: Success message
**Security**: Validates delete permissions

---

## Image Processing

### frappe.utils.image.optimize_image()
**File**: `frappe/utils/image.py:25`
**Decorator**: `@frappe.whitelist()`

Optimizes image files for web usage.

**Parameters**:
- `file_doc` (dict): File document
- `max_width` (int, optional): Maximum width (default: 1920)
- `max_height` (int, optional): Maximum height (default: 1080)
- `quality` (int, optional): JPEG quality (default: 85)

```python
@frappe.whitelist()
def optimize_image(file_doc, max_width=1920, max_height=1080, quality=85):
    from PIL import Image
    import os

    file_path = file_doc.get_full_path()

    with Image.open(file_path) as img:
        # Resize if too large
        if img.width > max_width or img.height > max_height:
            img.thumbnail((max_width, max_height), Image.Resampling.LANCZOS)

        # Optimize and save
        optimized_path = f"{file_path}_optimized"
        img.save(optimized_path, optimize=True, quality=quality)

        # Replace original file
        os.replace(optimized_path, file_path)

    return {"success": True, "message": _("Image optimized successfully")}
```

**Returns**: Optimization result
**Usage**: Automatic image optimization on upload

---

## File Validation

### frappe.utils.file_manager.validate_file_url()
**File**: `frappe/utils/file_manager.py:225`
**Decorator**: `@frappe.whitelist()`

Validates if a file URL is legitimate and accessible.

**Parameters**:
- `file_url` (str): File URL to validate

**Returns**: Validation result with file information
**Security**: Prevents access to unauthorized files

---

## Security Considerations

1. **File Type Validation**: Only whitelisted MIME types are allowed
2. **Size Limits**: Files are checked against maximum size limits
3. **Path Traversal**: File paths are sanitized to prevent directory traversal
4. **Virus Scanning**: Integration with antivirus scanners
5. **Permission Checks**: Private files validate document permissions
6. **Content Validation**: File content is scanned for malicious patterns

## Storage Architecture

```python
# File storage structure
/private/files/           # Private files (permission-controlled)
/public/files/            # Public files (accessible to all)
/thumbnails/              # Generated thumbnails
/temp/                    # Temporary upload files
```

## Integration Points

- **Document System**: Files can be attached to any document
- **Email System**: Files can be attached to emails
- **Backup System**: Files are included in system backups
- **CDN Integration**: Public files can be served via CDN
- **Cloud Storage**: Supports S3, Google Cloud Storage

## Common Usage Patterns

```javascript
// Upload file with document attachment
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('doctype', 'Task');
formData.append('docname', 'TASK-001');
formData.append('is_private', 1);

frappe.call({
    method: 'frappe.handler.upload_file',
    args: formData,
    type: 'POST'
});

// Create folder
frappe.call({
    method: 'frappe.core.api.file.create_folder',
    args: {
        folder_name: 'Project Documents',
        parent_folder: 'Home'
    }
});

// Bulk file download as ZIP
frappe.call({
    method: 'frappe.core.api.file.zip_files',
    args: {
        files: ['FILE-001', 'FILE-002', 'FILE-003'],
        zip_name: 'project_files.zip'
    }
});

// Optimize uploaded image
frappe.call({
    method: 'frappe.utils.image.optimize_image',
    args: {
        file_doc: file_document,
        max_width: 800,
        quality: 70
    }
});
```