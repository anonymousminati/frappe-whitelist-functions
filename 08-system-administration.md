# System Administration Functions

This document covers whitelist functions related to system administration, permissions, modules, data imports, and server management.

## Permission Management

### frappe.core.page.permission_manager.get_roles_and_doctypes()
**File**: `frappe/core/page/permission_manager/permission_manager.py:25`
**Decorator**: `@frappe.whitelist()`

Retrieves all roles and doctypes for permission management interface.

```python
@frappe.whitelist()
def get_roles_and_doctypes():
    frappe.only_for("System Manager")

    roles = frappe.get_all("Role", fields=["name"], order_by="name")
    doctypes = frappe.get_all(
        "DocType",
        fields=["name"],
        filters={"custom": 0, "istable": 0},
        order_by="name"
    )

    return {
        "roles": [r.name for r in roles],
        "doctypes": [d.name for d in doctypes]
    }
```

**Returns**: Dictionary with roles and doctypes lists
**Security**: Restricted to System Manager
**Usage**: Permission manager UI

---

### frappe.core.page.permission_manager.get_permissions()
**File**: `frappe/core/page/permission_manager/permission_manager.py:55`
**Decorator**: `@frappe.whitelist()`

Gets permission matrix for a specific doctype.

**Parameters**:
- `doctype` (str): Document type to get permissions for

```python
@frappe.whitelist()
def get_permissions(doctype):
    frappe.only_for("System Manager")

    permissions = frappe.get_all(
        "Custom DocPerm",
        fields=["*"],
        filters={"parent": doctype},
        order_by="permlevel, role"
    )

    # Include standard permissions
    meta = frappe.get_meta(doctype)
    standard_permissions = meta.permissions

    return {
        "custom_permissions": permissions,
        "standard_permissions": standard_permissions,
        "doctype": doctype
    }
```

**Returns**: Complete permission matrix
**Security**: System Manager only

---

### frappe.core.page.permission_manager.update_permission()
**File**: `frappe/core/page/permission_manager/permission_manager.py:85`
**Decorator**: `@frappe.whitelist()`

Updates or creates custom permissions for a role and doctype.

**Parameters**:
- `doctype` (str): Document type
- `role` (str): Role name
- `permlevel` (int): Permission level
- `ptype` (str): Permission type (read, write, create, delete, etc.)
- `value` (int): Permission value (0 or 1)

```python
@frappe.whitelist()
def update_permission(doctype, role, permlevel, ptype, value):
    frappe.only_for("System Manager")

    # Check if custom permission exists
    custom_perm = frappe.db.get_value(
        "Custom DocPerm",
        {
            "parent": doctype,
            "role": role,
            "permlevel": permlevel
        }
    )

    if custom_perm:
        # Update existing permission
        doc = frappe.get_doc("Custom DocPerm", custom_perm)
        doc.set(ptype, value)
        doc.save()
    else:
        # Create new permission
        doc = frappe.get_doc({
            "doctype": "Custom DocPerm",
            "parent": doctype,
            "parenttype": "DocType",
            "parentfield": "permissions",
            "role": role,
            "permlevel": permlevel,
            ptype: value
        })
        doc.insert()

    # Clear permission cache
    frappe.clear_cache(doctype=doctype)

    return {"success": True}
```

**Returns**: Success confirmation
**Side Effects**: Clears permission cache

---

## User Permissions Report

### frappe.core.report.permitted_documents_for_user.execute()
**File**: `frappe/core/report/permitted_documents_for_user/permitted_documents_for_user.py:25`
**Decorator**: `@frappe.whitelist()`

Generates report of documents a user has access to.

**Parameters**:
- `filters` (dict): Report filters including user, doctype, etc.

```python
@frappe.whitelist()
def execute(filters=None):
    frappe.only_for(["System Manager", "Administrator"])

    user = filters.get("user")
    doctype = filters.get("doctype")

    if not user or not doctype:
        return [], []

    # Get user roles
    user_roles = frappe.get_roles(user)

    # Get documents user can access
    accessible_docs = []

    docs = frappe.get_all(doctype, fields=["name", "owner", "modified"])

    for doc in docs:
        if frappe.has_permission(doctype, doc=doc.name, user=user):
            accessible_docs.append([
                doc.name,
                doc.owner,
                doc.modified,
                get_permission_summary(doctype, doc.name, user)
            ])

    columns = [
        {"fieldname": "name", "label": "Document", "width": 150},
        {"fieldname": "owner", "label": "Owner", "width": 150},
        {"fieldname": "modified", "label": "Modified", "width": 150},
        {"fieldname": "permissions", "label": "Permissions", "width": 200}
    ]

    return columns, accessible_docs
```

**Returns**: Report columns and data
**Security**: System Manager/Administrator only
**Usage**: Audit user permissions

---

## Module Management

### frappe.core.doctype.module_def.get_module_list()
**File**: `frappe/core/doctype/module_def/module_def.py:25`
**Decorator**: `@frappe.whitelist()`

Retrieves list of all modules in the system.

```python
@frappe.whitelist()
def get_module_list():
    modules = frappe.get_all(
        "Module Def",
        fields=["name", "app_name", "custom"],
        order_by="name"
    )

    # Add module statistics
    for module in modules:
        module.doctypes_count = frappe.db.count(
            "DocType",
            {"module": module.name}
        )
        module.reports_count = frappe.db.count(
            "Report",
            {"module": module.name}
        )

    return modules
```

**Returns**: List of modules with statistics
**Usage**: Module management interface

---

### frappe.modules.utils.export_customizations()
**File**: `frappe/modules/utils.py:445`
**Decorator**: `@frappe.whitelist()`

Exports customizations to module files for version control.

**Parameters**:
- `module` (str): Module name
- `doctype` (str): Document type to export
- `sync_on_migrate` (bool, optional): Sync during migration
- `with_permissions` (bool, optional): Include permissions

```python
@frappe.whitelist()
def export_customizations(module: str, doctype: str,
                         sync_on_migrate: bool = False,
                         with_permissions: bool = False):
    frappe.only_for("System Manager")

    # Export custom fields
    custom_fields = frappe.get_all(
        "Custom Field",
        filters={"dt": doctype},
        fields=["*"]
    )

    # Export property setters
    property_setters = frappe.get_all(
        "Property Setter",
        filters={"doc_type": doctype},
        fields=["*"]
    )

    # Create fixtures file
    fixtures_path = frappe.get_module_path(module, "fixtures")
    fixture_data = {
        "Custom Field": custom_fields,
        "Property Setter": property_setters
    }

    if with_permissions:
        permissions = frappe.get_all(
            "Custom DocPerm",
            filters={"parent": doctype},
            fields=["*"]
        )
        fixture_data["Custom DocPerm"] = permissions

    # Write to file
    with open(fixtures_path / f"{doctype.lower()}_customizations.json", "w") as f:
        json.dump(fixture_data, f, indent=2, default=str)

    return {"success": True, "message": _("Customizations exported successfully")}
```

**Returns**: Export status
**Security**: System Manager only
**Usage**: Version control of customizations

---

## Data Import Management

### frappe.core.doctype.data_import.get_preview()
**File**: `frappe/core/doctype/data_import/data_import.py:125`
**Decorator**: `@frappe.whitelist()`

Provides preview of data import before processing.

**Parameters**:
- `data_import` (str): Data Import document name

```python
@frappe.whitelist()
def get_preview(data_import):
    doc = frappe.get_doc("Data Import", data_import)
    doc.check_permission("read")

    # Parse import file
    data = doc.get_data_from_template_file()

    # Validate first few rows
    preview_data = []
    errors = []

    for i, row in enumerate(data[:10]):  # Preview first 10 rows
        try:
            validated_row = doc.validate_row(row)
            preview_data.append({
                "row_number": i + 1,
                "data": validated_row,
                "status": "Valid"
            })
        except Exception as e:
            preview_data.append({
                "row_number": i + 1,
                "data": row,
                "status": "Error",
                "error": str(e)
            })
            errors.append(f"Row {i + 1}: {str(e)}")

    return {
        "preview": preview_data,
        "total_rows": len(data),
        "errors": errors,
        "columns": doc.get_columns()
    }
```

**Returns**: Import preview with validation results
**Usage**: Data import wizard

---

### frappe.core.doctype.data_import.start_import()
**File**: `frappe/core/doctype/data_import/data_import.py:185`
**Decorator**: `@frappe.whitelist()`

Starts the data import process.

**Parameters**:
- `data_import` (str): Data Import document name

```python
@frappe.whitelist()
def start_import(data_import):
    doc = frappe.get_doc("Data Import", data_import)
    doc.check_permission("write")

    if doc.status == "In Progress":
        frappe.throw(_("Import is already in progress"))

    # Start background job
    frappe.enqueue(
        method=doc.start_import,
        queue="long",
        timeout=3600,
        job_name=f"data_import_{doc.name}"
    )

    doc.db_set("status", "In Progress")

    return {"success": True, "message": _("Import started in background")}
```

**Returns**: Job start confirmation
**Side Effects**: Starts background import job

---

## SMS Settings

### frappe.core.doctype.sms_settings.send_sms()
**File**: `frappe/core/doctype/sms_settings/sms_settings.py:65`
**Decorator**: `@frappe.whitelist()`

Sends SMS using configured SMS gateway.

**Parameters**:
- `message` (str): SMS message text
- `mobile_no` (str): Mobile number (with country code)

```python
@frappe.whitelist()
def send_sms(message, mobile_no):
    if not frappe.has_permission("SMS Settings", "write"):
        frappe.throw(_("Not allowed to send SMS"))

    sms_settings = frappe.get_doc("SMS Settings")

    if not sms_settings.sms_gateway_url:
        frappe.throw(_("SMS Gateway not configured"))

    # Validate mobile number
    if not mobile_no or len(mobile_no) < 10:
        frappe.throw(_("Invalid mobile number"))

    # Send SMS via gateway
    try:
        response = sms_settings.send_sms(mobile_no, message)
        return {
            "success": True,
            "message": _("SMS sent successfully"),
            "response": response
        }
    except Exception as e:
        frappe.log_error(f"SMS sending failed: {str(e)}")
        return {
            "success": False,
            "message": _("Failed to send SMS: {0}").format(str(e))
        }
```

**Returns**: SMS sending status
**Security**: Requires SMS Settings write permission
**Usage**: Automated SMS notifications

---

## Server Scripts

### frappe.core.doctype.server_script.execute()
**File**: `frappe/core/doctype/server_script/server_script.py:85`
**Decorator**: `@frappe.whitelist()`

Executes a server script with safety restrictions.

**Parameters**:
- `name` (str): Server Script document name
- `doc` (dict, optional): Document context

```python
@frappe.whitelist()
def execute(name, doc=None):
    frappe.only_for("System Manager")

    script = frappe.get_doc("Server Script", name)

    if not script.enabled:
        frappe.throw(_("Server Script is disabled"))

    # Execute with restricted environment
    restricted_globals = get_restricted_globals()

    if doc:
        restricted_globals["doc"] = frappe._dict(doc)

    try:
        exec(script.script, restricted_globals)
        return {
            "success": True,
            "message": _("Script executed successfully"),
            "logs": frappe.local.message_log
        }
    except Exception as e:
        frappe.log_error(f"Server Script execution failed: {str(e)}")
        return {
            "success": False,
            "error": str(e)
        }
```

**Returns**: Execution result
**Security**: System Manager only, restricted execution environment

---

## Session Defaults

### frappe.core.doctype.session_default_settings.get_session_defaults()
**File**: `frappe/core/doctype/session_default_settings/session_default_settings.py:25`
**Decorator**: `@frappe.whitelist()`

Retrieves user's session default values.

```python
@frappe.whitelist()
def get_session_defaults():
    user_defaults = frappe.db.get_value(
        "Session Default Settings",
        frappe.session.user,
        "session_defaults"
    ) or "{}"

    return json.loads(user_defaults)
```

**Returns**: User's session defaults as dictionary
**Usage**: Auto-filling form fields

---

### frappe.core.doctype.session_default_settings.set_session_default()
**File**: `frappe/core/doctype/session_default_settings/session_default_settings.py:45`
**Decorator**: `@frappe.whitelist()`

Sets a session default value for the current user.

**Parameters**:
- `key` (str): Default key (e.g., "company")
- `value` (str): Default value

**Returns**: Success confirmation
**Usage**: Remembering user preferences

---

## Access Logging

### frappe.core.doctype.access_log.make_access_log()
**File**: `frappe/core/doctype/access_log/access_log.py:25`
**Decorator**: `@frappe.whitelist()`

Creates access log entry for document access.

**Parameters**:
- `doctype` (str): Document type accessed
- `document` (str): Document name accessed
- `method` (str): Access method (read, write, etc.)

```python
@frappe.whitelist()
def make_access_log(doctype, document, method):
    # Create access log if enabled
    if frappe.db.get_single_value("System Settings", "enable_access_log"):
        access_log = frappe.get_doc({
            "doctype": "Access Log",
            "user": frappe.session.user,
            "export_from": doctype,
            "reference_document": document,
            "file_type": method,
            "timestamp": frappe.utils.now()
        })
        access_log.insert(ignore_permissions=True)

    return {"success": True}
```

**Returns**: Success status
**Usage**: Compliance and audit trails

---

## Security Considerations

1. **Role-Based Access**: Administrative functions restricted to System Manager
2. **Permission Validation**: All functions validate appropriate permissions
3. **Audit Logging**: Access to sensitive functions is logged
4. **Script Restrictions**: Server scripts run in sandboxed environment
5. **Data Validation**: Import functions validate data integrity

## Integration Points

- **User Management**: Permission functions integrate with role system
- **Module System**: Export functions work with module structure
- **Background Jobs**: Import functions use job queue
- **Email System**: SMS functions integrate with communication
- **Cache System**: Permission updates clear relevant caches

## Common Usage Patterns

```javascript
// Update document permission
frappe.call({
    method: 'frappe.core.page.permission_manager.permission_manager.update_permission',
    args: {
        doctype: 'Task',
        role: 'Employee',
        permlevel: 0,
        ptype: 'read',
        value: 1
    }
});

// Export customizations
frappe.call({
    method: 'frappe.modules.utils.export_customizations',
    args: {
        module: 'Custom App',
        doctype: 'Task',
        with_permissions: true
    }
});

// Start data import
frappe.call({
    method: 'frappe.core.doctype.data_import.data_import.start_import',
    args: {
        data_import: 'IMP-001'
    }
});

// Send SMS notification
frappe.call({
    method: 'frappe.core.doctype.sms_settings.sms_settings.send_sms',
    args: {
        message: 'Your order has been confirmed!',
        mobile_no: '+1234567890'
    }
});
```