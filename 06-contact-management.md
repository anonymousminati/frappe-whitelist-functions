# Contact Management Functions

This document covers whitelist functions related to contact management, address handling, vCard operations, and user invitations.

## Contact Operations

### frappe.contacts.doctype.contact.download_vcard()
**File**: `frappe/contacts/doctype/contact/contact.py:125`
**Decorator**: `@frappe.whitelist()`

Downloads a single contact as a vCard file.

**Parameters**:
- `contact` (str): Contact document name

```python
@frappe.whitelist()
def download_vcard(contact: str):
    contact = frappe.get_doc("Contact", contact)
    contact.check_permission("read")

    vcard_data = generate_vcard(contact)

    frappe.local.response.filename = f"{contact.name}.vcf"
    frappe.local.response.filecontent = vcard_data
    frappe.local.response.type = "download"
    frappe.local.response.headers = {
        "Content-Type": "text/vcard; charset=utf-8",
        "Content-Disposition": f'attachment; filename="{contact.name}.vcf"'
    }
```

**Returns**: vCard file download (.vcf)
**Security**: Validates read permission on contact
**Format**: Standard vCard 3.0 format

---

### frappe.contacts.doctype.contact.download_vcards()
**File**: `frappe/contacts/doctype/contact/contact.py:145`
**Decorator**: `@frappe.whitelist()`

Downloads multiple contacts as a single vCard file.

**Parameters**:
- `contacts` (str): JSON string of contact names

```python
@frappe.whitelist()
def download_vcards(contacts: str):
    import json

    contact_list = json.loads(contacts)
    vcard_data = ""

    for contact_name in contact_list:
        contact = frappe.get_doc("Contact", contact_name)
        contact.check_permission("read")
        vcard_data += generate_vcard(contact) + "\n"

    frappe.local.response.filename = "contacts.vcf"
    frappe.local.response.filecontent = vcard_data
    frappe.local.response.type = "download"
```

**Returns**: Combined vCard file with all contacts
**Usage**: Bulk contact export
**Security**: Validates permissions on each contact

---

### frappe.contacts.doctype.contact.invite_user()
**File**: `frappe/contacts/doctype/contact/contact.py:175`
**Decorator**: `@frappe.whitelist()`

Invites a contact to become a system user.

**Parameters**:
- `contact` (str): Contact document name

```python
@frappe.whitelist()
def invite_user(contact: str):
    contact = frappe.get_doc("Contact", contact)
    contact.check_permission()

    if not contact.email_id:
        frappe.throw(_("Contact must have an email address"))

    # Check if user already exists
    if frappe.db.exists("User", contact.email_id):
        frappe.throw(_("User with email {0} already exists").format(contact.email_id))

    # Create user invitation
    invitation = frappe.get_doc({
        "doctype": "User Invitation",
        "email": contact.email_id,
        "role_profile": "Contact User"  # Default role
    })
    invitation.insert()

    # Send invitation email
    invitation.send_invitation_email()

    frappe.msgprint(_("Invitation sent to {0}").format(contact.email_id))
```

**Returns**: Success message
**Side Effects**: Creates User Invitation and sends email
**Security**: Validates contact permissions and email uniqueness

---

### frappe.contacts.doctype.contact.get_contact_details()
**File**: `frappe/contacts/doctype/contact/contact.py:205`
**Decorator**: `@frappe.whitelist()`

Retrieves detailed contact information including linked documents.

**Parameters**:
- `contact` (str): Contact document name

```python
@frappe.whitelist()
def get_contact_details(contact):
    contact = frappe.get_doc("Contact", contact)
    contact.check_permission()

    # Get linked documents
    linked_docs = frappe.get_all(
        "Dynamic Link",
        filters={"parenttype": "Contact", "parent": contact.name},
        fields=["link_doctype", "link_name"]
    )

    return {
        "contact": contact.as_dict(),
        "linked_documents": linked_docs,
        "addresses": get_contact_addresses(contact.name)
    }
```

**Returns**: Complete contact information with relationships
**Usage**: Contact profile pages

---

### frappe.contacts.doctype.contact.contact_query()
**File**: `frappe/contacts/doctype/contact/contact.py:235`
**Decorator**: `@frappe.whitelist()`
**Additional**: `@frappe.validate_and_sanitize_search_inputs`

Searches contacts with advanced filtering for link fields.

**Parameters**:
- `doctype` (str): Contact doctype
- `txt` (str): Search text
- `searchfield` (str): Field to search in
- `start` (int): Pagination start
- `page_len` (int): Page length
- `filters` (dict): Additional filters

```python
@frappe.whitelist()
@frappe.validate_and_sanitize_search_inputs
def contact_query(doctype, txt, searchfield, start, page_len, filters):
    from frappe.desk.reportview import get_match_cond

    conditions = []

    # Build search conditions
    if txt:
        conditions.append(f"(contact_name like %(txt)s or email_id like %(txt)s)")

    # Add permission conditions
    conditions.append(get_match_cond(doctype))

    # Filter by linked documents if specified
    if filters.get("link_doctype") and filters.get("link_name"):
        conditions.append("""
            name in (
                select parent from `tabDynamic Link`
                where link_doctype = %(link_doctype)s
                and link_name = %(link_name)s
                and parenttype = 'Contact'
            )
        """)

    query = f"""
        select name, contact_name, email_id, phone
        from `tabContact`
        where {' and '.join(conditions)}
        order by contact_name
        limit %(start)s, %(page_len)s
    """

    return frappe.db.sql(query, {
        "txt": f"%{txt}%",
        "start": start,
        "page_len": page_len,
        **filters
    })
```

**Returns**: List of matching contacts
**Security**: Validates search inputs and applies permission filters

---

### frappe.contacts.doctype.contact.address_query()
**File**: `frappe/contacts/doctype/contact/contact.py:285`
**Decorator**: `@frappe.whitelist()`

Retrieves addresses linked to specific documents.

**Parameters**:
- `links` (str): JSON string of document links

**Returns**: List of addresses associated with the linked documents
**Usage**: Address selection in transactions

---

## Address Management

### frappe.contacts.doctype.address.get_default_address()
**File**: `frappe/contacts/doctype/address/address.py:125`
**Decorator**: `@frappe.whitelist()`

Gets the default address for a document.

**Parameters**:
- `doctype` (str): Document type
- `name` (str): Document name
- `sort_key` (str, optional): Sorting preference ("is_primary_address" or "is_shipping_address")

```python
@frappe.whitelist()
def get_default_address(doctype: str, name: str | None,
                       sort_key: str = "is_primary_address") -> str | None:
    if sort_key not in ["is_shipping_address", "is_primary_address"]:
        return None

    addresses = frappe.get_all(
        "Address",
        filters=[
            ["Dynamic Link", "link_doctype", "=", doctype],
            ["Dynamic Link", "link_name", "=", name],
        ],
        fields=["name", sort_key],
        order_by=f"{sort_key} desc"
    )

    return addresses[0].name if addresses else None
```

**Returns**: Default address name or None
**Usage**: Auto-filling address fields in transactions

---

### frappe.contacts.doctype.address.get_address_display()
**File**: `frappe/contacts/doctype/address/address.py:155`
**Decorator**: `@frappe.whitelist()`

Formats an address for display according to country templates.

**Parameters**:
- `address_dict` (dict|str): Address data or address name

```python
@frappe.whitelist()
def get_address_display(address_dict: dict | str | None) -> str | None:
    if isinstance(address_dict, str):
        address_dict = frappe.get_doc("Address", address_dict).as_dict()

    if not address_dict:
        return None

    template = get_address_template(address_dict.get("country"))

    return frappe.render_template(template, address_dict)
```

**Returns**: Formatted address string
**Usage**: Display addresses in print formats and UI

---

### frappe.contacts.doctype.address.address_query()
**File**: `frappe/contacts/doctype/address/address.py:185`
**Decorator**: `@frappe.whitelist()`
**Additional**: `@frappe.validate_and_sanitize_search_inputs`

Searches addresses with link filtering.

**Parameters**:
- Standard search parameters
- Filters for linked documents

**Returns**: List of matching addresses
**Security**: Validates search inputs and permissions

---

## Address Templates

### frappe.contacts.doctype.address_template.get_default_address_template()
**File**: `frappe/contacts/doctype/address_template/address_template.py:25`
**Decorator**: `@frappe.whitelist()`

Retrieves the default address template for formatting addresses.

```python
@frappe.whitelist()
def get_default_address_template() -> str:
    from pathlib import Path

    template_path = Path(frappe.get_app_path("frappe")) / "geo" / "address_template.html"

    with open(template_path, "r") as f:
        return f.read()
```

**Returns**: HTML template for address formatting
**Usage**: Address formatting in various countries

---

## Dynamic Link Management

### frappe.contacts.address_and_contact.filter_dynamic_link_doctypes()
**File**: `frappe/contacts/address_and_contact.py:25`
**Decorator**: `@frappe.whitelist()`
**Additional**: `@frappe.validate_and_sanitize_search_inputs`

Filters document types available for dynamic linking.

**Parameters**:
- `doctype` (str): Dynamic Link doctype
- `txt` (str): Search text
- `searchfield` (str): Field to search
- `start` (int): Pagination start
- `page_len` (int): Page length
- `filters` (dict): Additional filters

```python
@frappe.whitelist()
@frappe.validate_and_sanitize_search_inputs
def filter_dynamic_link_doctypes(doctype, txt: str, searchfield,
                                start, page_len, filters: dict):
    # Get all doctypes that can have addresses/contacts
    link_doctypes = frappe.get_all(
        "DocType",
        filters={
            "name": ["in", get_dynamic_link_doctypes()],
            "name": ["like", f"%{txt}%"]
        },
        fields=["name", "description"],
        start=start,
        limit=page_len
    )

    return [[d.name, d.description] for d in link_doctypes]
```

**Returns**: List of linkable document types
**Usage**: Dropdown options for dynamic links

---

## vCard Generation

### Contact vCard Format
```vcard
BEGIN:VCARD
VERSION:3.0
FN:John Doe
N:Doe;John;;;
ORG:Acme Corporation
TITLE:Sales Manager
EMAIL;TYPE=WORK:john.doe@acme.com
TEL;TYPE=WORK:+1-555-123-4567
TEL;TYPE=CELL:+1-555-987-6543
ADR;TYPE=WORK:;;123 Main St;Anytown;CA;12345;USA
URL:https://www.acme.com
NOTE:Key contact for sales inquiries
END:VCARD
```

## Security Considerations

1. **Permission Validation**: All functions validate read/write permissions
2. **Email Uniqueness**: User invitations check for existing accounts
3. **Data Sanitization**: Address and contact data is sanitized
4. **Link Validation**: Dynamic links validate document existence
5. **Search Security**: Search functions prevent SQL injection

## Integration Points

- **User Management**: Contact invitations create user accounts
- **Document System**: Addresses and contacts link to any document
- **Email System**: Contact information populates email fields
- **Print System**: Address templates format printed addresses
- **Mobile Apps**: vCard export enables mobile contact sync

## Common Usage Patterns

```javascript
// Download contact as vCard
frappe.call({
    method: 'frappe.contacts.doctype.contact.contact.download_vcard',
    args: {
        contact: 'CONT-001'
    }
});

// Get default address for customer
frappe.call({
    method: 'frappe.contacts.doctype.address.address.get_default_address',
    args: {
        doctype: 'Customer',
        name: 'CUST-001',
        sort_key: 'is_primary_address'
    }
});

// Invite contact to become user
frappe.call({
    method: 'frappe.contacts.doctype.contact.contact.invite_user',
    args: {
        contact: 'CONT-001'
    }
});

// Search contacts for a specific customer
frappe.call({
    method: 'frappe.contacts.doctype.contact.contact.contact_query',
    args: {
        doctype: 'Contact',
        txt: 'john',
        searchfield: 'contact_name',
        filters: {
            link_doctype: 'Customer',
            link_name: 'CUST-001'
        }
    }
});

// Get formatted address display
frappe.call({
    method: 'frappe.contacts.doctype.address.address.get_address_display',
    args: {
        address_dict: {
            address_line1: '123 Main St',
            city: 'Anytown',
            state: 'CA',
            pincode: '12345',
            country: 'United States'
        }
    }
});
```

## Address Template Example

```html
<!-- Default Address Template -->
{{ address_line1 }}<br>
{% if address_line2 %}{{ address_line2 }}<br>{% endif %}
{{ city }}{% if state %}, {{ state }}{% endif %} {{ pincode }}<br>
{% if country %}{{ country }}{% endif %}

<!-- European Address Template -->
{{ address_line1 }}<br>
{% if address_line2 %}{{ address_line2 }}<br>{% endif %}
{{ pincode }} {{ city }}<br>
{% if country %}{{ country }}{% endif %}
```

## Data Relationships

```python
# Contact → Address relationship via Dynamic Link
Contact
├── Dynamic Links
│   ├── Customer (link_doctype: "Customer", link_name: "CUST-001")
│   └── Supplier (link_doctype: "Supplier", link_name: "SUPP-001")
└── Addresses (via Dynamic Link)

# Address → Multiple Documents
Address
└── Dynamic Links
    ├── Customer (link_doctype: "Customer", link_name: "CUST-001")
    ├── Sales Order (link_doctype: "Sales Order", link_name: "SO-001")
    └── Delivery Note (link_doctype: "Delivery Note", link_name: "DN-001")
```