# Core Framework Functions

This document covers the fundamental whitelist functions that handle authentication, sessions, real-time updates, and basic framework operations.

## Authentication & Sessions

### frappe.handler.logout()
**File**: `frappe/handler.py:156`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Logs out the current user and clears session data.

```python
@frappe.whitelist(allow_guest=True)
def logout():
    frappe.local.login_manager.logout()
    frappe.local.db.commit()
```

**Usage**:
```javascript
frappe.call({
    method: 'logout'
});
```

**Returns**: None (clears session)

---

### frappe.handler.web_logout()
**File**: `frappe/handler.py:162`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Logs out user and returns appropriate web response for web pages.

**Usage**: Typically called from web forms
**Returns**: Web response object

---

### frappe.sessions.clear()
**File**: `frappe/sessions.py:134`
**Decorator**: `@frappe.whitelist()`

Clears the current user's session cache and commits to database.

```python
@frappe.whitelist()
def clear():
    frappe.local.session_obj.update(force=True)
    frappe.local.db.commit()
```

**Usage**: Used to refresh session data
**Returns**: None

---

### frappe.sessions.get_boot_assets_json()
**File**: `frappe/sessions.py:139`
**Decorator**: `@frappe.whitelist()`

Returns the boot assets JSON required for client initialization.

**Returns**: JSON object with client assets

---

## Real-time Communications

### frappe.realtime.can_subscribe_doc()
**File**: `frappe/realtime.py:85`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Validates if the current user can subscribe to real-time updates for a specific document.

**Parameters**:
- `doctype` (str): The document type
- `docname` (str): The document name

```python
@frappe.whitelist(allow_guest=True)
def can_subscribe_doc(doctype: str, docname: str) -> bool:
    frappe.has_permission(doctype, doc=docname, throw=True)
    return True
```

**Returns**: Boolean indicating subscription permission
**Security**: Validates user has read permission on the document

---

### frappe.realtime.can_subscribe_doctype()
**File**: `frappe/realtime.py:91`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Validates if the current user can subscribe to real-time updates for a document type.

**Parameters**:
- `doctype` (str): The document type

**Returns**: Boolean indicating subscription permission
**Security**: Checks if user has any permission on the doctype

---

### frappe.realtime.get_user_info()
**File**: `frappe/realtime.py:107`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Returns current user information for real-time connections.

**Returns**:
```python
{
    'user': frappe.session.user,
    'user_type': user_type
}
```

---

## Search & Discovery

### frappe.search.web_search()
**File**: `frappe/search/__init__.py:76`
**Decorator**: `@frappe.whitelist()`

Performs website search functionality.

**Parameters**:
- `query` (str): Search query
- `scope` (str, optional): Search scope
- `limit` (int, optional): Maximum results (default: 20)

```python
@frappe.whitelist()
def web_search(query, scope=None, limit=20):
    return WebsiteSearch(query, scope, limit).get_results()
```

**Returns**: List of search results
**Usage**: Powers website search functionality

---

## Basic Framework Operations

### frappe.ping()
**File**: `frappe/__init__.py:1967`
**Decorator**: `@frappe.whitelist(allow_guest=True)`

Simple health check endpoint that returns "pong".

```python
@frappe.whitelist(allow_guest=True)
def ping():
    return "pong"
```

**Usage**:
```bash
curl https://yoursite.com/api/method/ping
```

**Returns**: String "pong"
**Purpose**: System health monitoring and API connectivity testing

---

### frappe.rename_doc()
**File**: `frappe/__init__.py:1972`
**Decorator**: `@frappe.whitelist()`

Renames a document with validation and related document updates.

**Parameters**:
- `doctype` (str): Document type
- `old` (str): Current document name
- `new` (str): New document name
- `force` (bool, optional): Force rename without validation
- `merge` (bool, optional): Merge with existing document
- `update_referernces` (bool, optional): Update references in other documents
- `make_new_doc` (bool, optional): Create new document instead of rename

```python
@frappe.whitelist()
def rename_doc(doctype, old, new, force=False, merge=False, ...):
    return frappe.model.rename_doc.rename_doc(
        doctype, old, new, force, merge, ...
    )
```

**Returns**: New document name
**Security**: Validates user has write permission on document
**Side Effects**: Updates all references in the system

---

## Push Notifications

### frappe.push_notification.auth_webhook()
**File**: `frappe/push_notification.py:89`
**Decorator**: `@frappe.whitelist(allow_guest=True, methods=["GET"])`

Authentication webhook for push notification relay service.

**HTTP Method**: GET only
**Returns**: Authentication token for push notification relay

---

### frappe.push_notification.subscribe()
**File**: `frappe/push_notification.py:95`
**Decorator**: `@frappe.whitelist(methods=["GET"])`

Subscribe user to push notifications.

**Parameters**:
- `fcm_token` (str): Firebase Cloud Messaging token
- `project_name` (str): Project identifier

**Returns**:
```python
{
    'success': bool,
    'message': str
}
```

---

### frappe.push_notification.unsubscribe()
**File**: `frappe/push_notification.py:100`
**Decorator**: `@frappe.whitelist(methods=["GET"])`

Unsubscribe user from push notifications.

**Parameters**:
- `fcm_token` (str): Firebase Cloud Messaging token
- `project_name` (str): Project identifier

**Returns**:
```python
{
    'success': bool,
    'message': str
}
```

---

## Security Considerations

1. **Guest Access**: Functions with `allow_guest=True` can be called without authentication
2. **Real-time Permissions**: All real-time functions validate document permissions
3. **Input Validation**: Core functions perform basic input sanitization
4. **Session Management**: Session functions properly clear sensitive data
5. **Health Checks**: Ping endpoint is safe for public access

## Integration Points

- **WebSocket**: Real-time functions integrate with SocketIO
- **Client Boot**: Boot assets function loads initial client state
- **Search System**: Web search integrates with full-text search
- **Notification System**: Push notification functions work with FCM
- **Document System**: Rename function maintains referential integrity