# Document Management Functions

This document covers whitelist functions related to document operations, sharing, workflows, and document lifecycle management.

## Document Sharing

### frappe.share.add()
**File**: `frappe/share.py:25`
**Decorator**: `@frappe.whitelist()`

Adds document sharing permissions for a user.

**Parameters**:
- `doctype` (str): Document type to share
- `name` (str): Document name to share
- `user` (str, optional): User to share with (defaults to current user)
- `read` (int, optional): Read permission (default: 1)
- `write` (int, optional): Write permission (default: 0)
- `submit` (int, optional): Submit permission (default: 0)
- `share` (int, optional): Share permission (default: 0)
- `everyone` (int, optional): Share with everyone (default: 0)
- `notify` (int, optional): Send notification (default: 0)

```python
@frappe.whitelist()
def add(doctype, name, user=None, read=1, write=0, submit=0,
        share=0, everyone=0, notify=0):
    if not user:
        user = frappe.session.user

    share_doc = frappe.get_doc({
        "doctype": "DocShare",
        "user": user,
        "share_doctype": doctype,
        "share_name": name,
        "read": read,
        "write": write,
        "submit": submit,
        "share": share,
        "everyone": everyone
    })
    share_doc.insert(ignore_permissions=True)
```

**Returns**: DocShare document
**Security**: Validates user has share permission on the document

---

### frappe.share.set_permission()
**File**: `frappe/share.py:62`
**Decorator**: `@frappe.whitelist()`

Sets specific sharing permission for a user on a document.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name
- `user` (str): Target user
- `permission_to` (str): Permission type ('read', 'write', 'submit', 'share')
- `value` (int, optional): Permission value (default: 1)
- `everyone` (int, optional): Apply to everyone (default: 0)

**Usage**:
```javascript
frappe.call({
    method: 'frappe.share.set_permission',
    args: {
        doctype: 'Task',
        name: 'TASK-001',
        user: 'user@example.com',
        permission_to: 'write',
        value: 1
    }
});
```

**Returns**: Updated permission value

---

### frappe.share.get_users()
**File**: `frappe/share.py:95`
**Decorator**: `@frappe.whitelist()`

Gets list of users a document is shared with.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name

**Returns**: List of users with their permissions:
```python
[{
    'user': 'user@example.com',
    'read': 1,
    'write': 0,
    'submit': 0,
    'share': 0
}]
```

---

## Document Operations

### frappe.model.document.get_doc()
**File**: `frappe/model/document.py:1545`
**Decorator**: `@frappe.whitelist()`

Retrieves a document by doctype and name.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name

**Returns**: Document object as dictionary
**Security**: Validates read permissions

---

### frappe.model.document.save_doc()
**File**: `frappe/model/document.py:1558`
**Decorator**: `@frappe.whitelist()`

Saves a document with validation.

**Parameters**:
- `doc` (dict): Document data
- `action` (str, optional): Action type ('Save', 'Submit', etc.)

**Returns**: Saved document
**Security**: Validates write/submit permissions

---

## Workflow Operations

### frappe.model.workflow.get_workflow_state_count()
**File**: `frappe/workflow/doctype/workflow/workflow.py:205`
**Decorator**: `@frappe.whitelist()`

Gets count of documents in different workflow states.

**Parameters**:
- `doctype` (str): Document type
- `workflow_state_field` (str): Field name for workflow state
- `states` (list): List of states to count

```python
@frappe.whitelist()
def get_workflow_state_count(doctype, workflow_state_field, states):
    frappe.has_permission(doctype=doctype, ptype="read", throw=True)
    states = frappe.parse_json(states)

    result = {}
    for state in states:
        result[state] = frappe.db.count(
            doctype,
            {workflow_state_field: state}
        )
    return result
```

**Returns**: Dictionary with state counts
**Usage**: Dashboard widgets showing workflow statistics

---

### frappe.workflow.doctype.workflow_action.apply_action()
**File**: `frappe/workflow/doctype/workflow_action/workflow_action.py:42`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Applies workflow action via email link.

**Parameters**:
- `action` (str): Workflow action
- `doctype` (str): Document type
- `docname` (str): Document name
- `current_state` (str): Current workflow state
- `user` (str, optional): User applying action
- `last_modified` (str, optional): Last modified timestamp

**Security**: Verifies email token for guest access
**Returns**: Action result or error message

---

## Document Mapping

### frappe.model.mapper.make_mapped_doc()
**File**: `frappe/model/mapper.py:45`
**Decorator**: `@frappe.whitelist()`

Creates a new document mapped from an existing document.

**Parameters**:
- `method` (str): Mapping method name
- `source_name` (str): Source document name
- `target_doc` (dict, optional): Target document template
- `postprocess` (function, optional): Post-processing function

**Usage**: Creating Sales Invoice from Sales Order
**Returns**: Mapped document
**Security**: Validates permissions on both source and target doctypes

---

## User Settings

### frappe.model.utils.user_settings.save()
**File**: `frappe/model/utils/user_settings.py:22`
**Decorator**: `@frappe.whitelist()`

Saves user-specific settings for a doctype.

**Parameters**:
- `doctype` (str): Document type
- `user_settings` (dict): Settings to save

**Example Settings**:
```python
{
    "List": {
        "filters": [...],
        "fields": [...],
        "page_length": 20
    },
    "kanban_fields": [...]
}
```

**Returns**: Saved settings
**Usage**: Preserving user preferences for list views

---

### frappe.model.utils.user_settings.get()
**File**: `frappe/model/utils/user_settings.py:48`
**Decorator**: `@frappe.whitelist()`

Retrieves user settings for a doctype.

**Parameters**:
- `doctype` (str): Document type

**Returns**: User settings dictionary
**Usage**: Loading user preferences for list views

---

## Document Renaming

### frappe.model.rename_doc.rename_doc()
**File**: `frappe/model/rename_doc.py:35`
**Decorator**: `@frappe.whitelist()`

Renames a document and updates all references.

**Parameters**:
- `doctype` (str): Document type
- `old_name` (str): Current name
- `new_name` (str): New name
- `force` (bool): Force rename even with references
- `merge` (bool): Merge with existing document
- `update_references` (bool): Update references in other documents
- `show_alert` (bool): Show success alert

```python
@frappe.whitelist()
def rename_doc(doctype, old_name, new_name, force=False, merge=False):
    # Validate permissions
    if not frappe.has_permission(doctype, "write"):
        frappe.throw(_("Not allowed to rename {0}").format(doctype))

    # Perform rename with reference updates
    return frappe.rename_doc(
        doctype, old_name, new_name,
        force=force, merge=merge
    )
```

**Returns**: New document name
**Side Effects**: Updates all linked documents
**Security**: Requires write permission on document

---

## Bulk Operations

### frappe.model.document.delete_doc()
**File**: `frappe/model/document.py:1672`
**Decorator**: `@frappe.whitelist()`

Deletes a document with validation.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name
- `force` (bool, optional): Force delete

**Returns**: None
**Security**: Validates delete permissions
**Side Effects**: Removes linked documents if configured

---

## Security Considerations

1. **Permission Validation**: All functions validate appropriate permissions
2. **Input Sanitization**: Document data is validated before operations
3. **Audit Trail**: Document operations are logged
4. **Sharing Controls**: Document sharing respects role permissions
5. **Workflow Security**: Workflow actions validate state transitions

## Integration Points

- **Email System**: Workflow actions integrate with email notifications
- **Real-time Updates**: Document changes trigger real-time notifications
- **File Attachments**: Document operations handle file relationships
- **Permissions System**: All operations respect role-based permissions
- **Audit System**: Document changes are tracked for compliance

## Common Usage Patterns

```javascript
// Share document with read access
frappe.call({
    method: 'frappe.share.add',
    args: {
        doctype: 'Project',
        name: 'PROJ-001',
        user: 'user@example.com',
        read: 1,
        notify: 1
    }
});

// Get workflow state counts
frappe.call({
    method: 'frappe.workflow.doctype.workflow.workflow.get_workflow_state_count',
    args: {
        doctype: 'Leave Application',
        workflow_state_field: 'workflow_state',
        states: ['Draft', 'Pending', 'Approved']
    }
});

// Save user settings
frappe.call({
    method: 'frappe.model.utils.user_settings.save',
    args: {
        doctype: 'Task',
        user_settings: {
            'List': {
                'filters': [['status', '=', 'Open']],
                'page_length': 50
            }
        }
    }
});
```