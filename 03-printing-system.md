# Printing System Functions

This document covers whitelist functions related to print formats, PDF generation, network printing, and print settings.

## Print Format Management

### frappe.printing.doctype.print_format.make_default()
**File**: `frappe/printing/doctype/print_format/print_format.py:25`
**Decorator**: `@frappe.whitelist()`

Sets a print format as the default for its document type.

**Parameters**:
- `name` (str): Print format name

```python
@frappe.whitelist()
def make_default(name: str):
    print_format = frappe.get_doc("Print Format", name)
    print_format.check_permission("write")

    # Clear existing defaults
    frappe.db.sql(
        "UPDATE `tabPrint Format` SET is_default = 0 WHERE doc_type = %s",
        print_format.doc_type
    )

    # Set as default
    print_format.db_set("is_default", 1)
```

**Returns**: None
**Security**: Validates write permission on print format

---

## Print Preview & Generation

### frappe.printing.page.print.download_multi_pdf()
**File**: `frappe/printing/page/print/print.py:25`
**Decorator**: `@frappe.whitelist()`

Downloads multiple documents as a single PDF file.

**Parameters**:
- `doctype` (str): Document type
- `name` (list): List of document names
- `format` (str, optional): Print format name
- `no_letterhead` (int, optional): Exclude letterhead

**Usage**:
```javascript
frappe.call({
    method: 'frappe.printing.page.print.download_multi_pdf',
    args: {
        doctype: 'Sales Invoice',
        name: ['INV-001', 'INV-002', 'INV-003'],
        format: 'Standard',
        no_letterhead: 0
    }
});
```

**Returns**: PDF file download
**Security**: Validates read permission on all documents

---

### frappe.utils.print_format.download_pdf()
**File**: `frappe/utils/print_format.py:45`
**Decorator**: `@frappe.whitelist()`

Downloads a single document as PDF.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name
- `format` (str, optional): Print format name
- `doc` (dict, optional): Document data
- `no_letterhead` (int, optional): Exclude letterhead
- `language` (str, optional): Language for printing
- `letterhead` (str, optional): Letterhead name

```python
@frappe.whitelist()
def download_pdf(doctype, name, format=None, doc=None, no_letterhead=0,
                language=None, letterhead=None):
    doc = doc or frappe.get_doc(doctype, name)
    doc.check_permission("read")

    html = frappe.get_print(
        doctype, name, format, doc=doc,
        no_letterhead=no_letterhead,
        letterhead=letterhead
    )

    return frappe.utils.pdf.get_pdf(html, {
        "orientation": "Portrait"
    })
```

**Returns**: PDF file
**Security**: Validates read permission on document

---

## Print Format Builder

### frappe.printing.page.print_format_builder.get_google_fonts()
**File**: `frappe/printing/page/print_format_builder/print_format_builder.py:15`
**Decorator**: `@frappe.whitelist()`

Retrieves list of available Google Fonts for print formats.

**Returns**: List of Google Font families
**Usage**: Font selection in print format builder

---

### frappe.printing.page.print_format_builder_beta.get_google_fonts()
**File**: `frappe/printing/page/print_format_builder_beta/print_format_builder_beta.py:15`
**Decorator**: `@frappe.whitelist()`

Beta version of Google Fonts retrieval with enhanced features.

**Returns**: Enhanced Google Fonts list with preview data

---

## Network Printing

### frappe.printing.doctype.network_printer_settings.get_printers_list()
**File**: `frappe/printing/doctype/network_printer_settings/network_printer_settings.py:25`
**Decorator**: `@frappe.whitelist()` (method)

Gets list of available network printers from CUPS server.

**Parameters**:
- `ip` (str, optional): CUPS server IP (default: "127.0.0.1")
- `port` (int, optional): CUPS server port (default: 631)

```python
@frappe.whitelist()
def get_printers_list(self, ip="127.0.0.1", port=631):
    printer_list = []
    try:
        import cups

        cups.setServer(ip)
        cups.setPort(port)
        conn = cups.Connection()

        printers = conn.getPrinters()
        for printer_id, printer in printers.items():
            printer_list.append({
                'printer_name': printer_id,
                'printer_desc': printer.get('printer-info', ''),
                'location': printer.get('printer-location', '')
            })
    except Exception as e:
        frappe.throw(_("Failed to get printer list: {0}").format(str(e)))

    return printer_list
```

**Returns**: List of available printers
**Dependencies**: Requires `pycups` library

---

### frappe.printing.doctype.network_printer_settings.get_network_printer_settings()
**File**: `frappe/printing/doctype/network_printer_settings/network_printer_settings.py:52`
**Decorator**: `@frappe.whitelist()`

Retrieves all network printer settings configurations.

**Returns**: List of network printer setting names
**Usage**: Populating printer selection dropdowns

---

## Print Settings

### frappe.printing.doctype.print_settings.is_print_server_enabled()
**File**: `frappe/printing/doctype/print_settings/print_settings.py:15`
**Decorator**: `@frappe.whitelist()`

Checks if print server is enabled in system settings.

**Returns**: Boolean indicating print server status
**Usage**: Conditional display of network printing options

---

## PDF Generation Utilities

### frappe.utils.pdf.get_pdf()
**File**: `frappe/utils/pdf.py:25`
**Decorator**: `@frappe.whitelist()`

Generates PDF from HTML content.

**Parameters**:
- `html` (str): HTML content
- `options` (dict, optional): PDF generation options

**Options**:
```python
{
    'orientation': 'Portrait',  # or 'Landscape'
    'page-size': 'A4',
    'margin-top': '1cm',
    'margin-bottom': '1cm',
    'margin-left': '1cm',
    'margin-right': '1cm',
    'encoding': 'UTF-8',
    'no-outline': None
}
```

**Returns**: PDF binary data
**Dependencies**: Requires wkhtmltopdf or WeasyPrint

---

### frappe.utils.weasyprint.get_pdf()
**File**: `frappe/utils/weasyprint.py:15`
**Decorator**: `@frappe.whitelist()`

Generates PDF using WeasyPrint library (alternative to wkhtmltopdf).

**Parameters**:
- `html` (str): HTML content
- `options` (dict, optional): WeasyPrint options

**Returns**: PDF binary data
**Advantages**: Better CSS3 support, faster rendering

---

## Print Format Validation

### frappe.printing.doctype.print_format.validate_print_format()
**File**: `frappe/printing/doctype/print_format/print_format.py:68`
**Decorator**: `@frappe.whitelist()`

Validates print format HTML and Jinja syntax.

**Parameters**:
- `html` (str): Print format HTML
- `doc_type` (str): Target document type

**Returns**:
```python
{
    'valid': bool,
    'errors': [list of error messages],
    'warnings': [list of warning messages]
}
```

**Usage**: Real-time validation in print format builder

---

## Print Preview Functions

### frappe.utils.print_format.read_multi_pdf()
**File**: `frappe/utils/print_format.py:125`
**Decorator**: `@frappe.whitelist()`

Generates print preview for multiple documents.

**Parameters**:
- `doctype` (str): Document type
- `names` (list): List of document names
- `format` (str): Print format name

**Returns**: Combined HTML preview
**Usage**: Bulk print preview

---

## Security Considerations

1. **Document Permissions**: All print functions validate read permissions
2. **Print Format Access**: Users need appropriate permissions to modify formats
3. **Network Security**: Network printer functions validate server connections
4. **PDF Generation**: Server-side PDF generation prevents client-side exploits
5. **Template Security**: Print format HTML is validated for security risks

## Integration Points

- **Document System**: Integrates with all document types
- **File System**: Generated PDFs are stored as file attachments
- **Email System**: Print outputs can be attached to emails
- **Workflow System**: Print triggers can be workflow-based
- **Permissions**: Respects document-level and role-based permissions

## Common Usage Patterns

```javascript
// Download single PDF
frappe.call({
    method: 'frappe.utils.print_format.download_pdf',
    args: {
        doctype: 'Sales Invoice',
        name: 'INV-001',
        format: 'GST Invoice',
        no_letterhead: 0
    }
});

// Set default print format
frappe.call({
    method: 'frappe.printing.doctype.print_format.print_format.make_default',
    args: {
        name: 'Custom Invoice Format'
    }
});

// Get network printers
frappe.call({
    method: 'frappe.printing.doctype.network_printer_settings.network_printer_settings.get_printers_list',
    args: {
        ip: '192.168.1.100',
        port: 631
    }
});

// Bulk PDF download
frappe.call({
    method: 'frappe.printing.page.print.download_multi_pdf',
    args: {
        doctype: 'Delivery Note',
        name: ['DN-001', 'DN-002', 'DN-003'],
        format: 'Delivery Note'
    }
});
```

## Configuration Examples

```python
# PDF Options
pdf_options = {
    'orientation': 'Landscape',
    'page-size': 'A3',
    'margin-top': '2cm',
    'margin-bottom': '2cm',
    'encoding': 'UTF-8'
}

# Network Printer Settings
printer_config = {
    'printer_name': 'HP LaserJet',
    'ip_address': '192.168.1.50',
    'port': 631,
    'default_print_language': 'en'
}
```