# Social Features & Gamification

This document covers whitelist functions related to the social features and gamification system in Frappe Framework, including energy points, reviews, and user engagement.

## Energy Points System

### frappe.social.doctype.energy_point_log.add_review_points()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:285`
**Decorator**: `@frappe.whitelist()`

Adds review points to a user (System Manager only).

**Parameters**:
- `user` (str): User to award points to
- `points` (int): Number of review points to add

```python
@frappe.whitelist()
def add_review_points(user, points):
    frappe.only_for("System Manager")

    create_review_points_log(user, points)

    frappe.msgprint(
        _("Added {0} review points to {1}").format(points, user)
    )
```

**Returns**: None (shows success message)
**Security**: Restricted to System Manager
**Usage**: Manual point adjustments by administrators

---

### frappe.social.doctype.energy_point_log.get_energy_points()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:295`
**Decorator**: `@frappe.whitelist()`

Retrieves energy and review points for a specific user.

**Parameters**:
- `user` (str): User to get points for

```python
@frappe.whitelist()
def get_energy_points(user):
    points = get_user_energy_and_review_points(user)
    return frappe._dict(points.get(user, {}))
```

**Returns**: Dictionary with user's points:
```python
{
    'energy_points': 150,
    'review_points': 25,
    'given_points': 75
}
```

**Usage**: Displaying user statistics in profile

---

### frappe.social.doctype.energy_point_log.get_user_energy_and_review_points()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:305`
**Decorator**: `@frappe.whitelist()`

Retrieves comprehensive points data for one or all users.

**Parameters**:
- `user` (str, optional): Specific user (defaults to all users)
- `from_date` (str, optional): Start date for filtering
- `as_dict` (bool, optional): Return as dictionary (default: True)

```python
@frappe.whitelist()
def get_user_energy_and_review_points(user=None, from_date=None, as_dict=True):
    conditions = ""
    given_points_condition = ""

    if user:
        conditions += " and user = %(user)s"

    if from_date:
        conditions += " and creation >= %(from_date)s"
        given_points_condition = " and creation >= %(from_date)s"

    # Get energy points (points received by user)
    energy_points = frappe.db.sql(f"""
        select user, sum(points) as energy_points
        from `tabEnergy Point Log`
        where type != 'Review' {conditions}
        group by user
    """, {"user": user, "from_date": from_date}, as_dict=True)

    # Get review points (points user can give to others)
    review_points = frappe.db.sql(f"""
        select user, sum(points) as review_points
        from `tabEnergy Point Log`
        where type = 'Review' {conditions}
        group by user
    """, {"user": user, "from_date": from_date}, as_dict=True)

    # Get points given by user
    given_points = frappe.db.sql(f"""
        select owner as user, sum(points) as given_points
        from `tabEnergy Point Log`
        where type = 'Review' and owner != user {given_points_condition}
        group by owner
    """, {"from_date": from_date}, as_dict=True)

    # Combine results
    result = {}
    for point_data in energy_points:
        user_key = point_data.user
        result[user_key] = {"energy_points": point_data.energy_points}

    for point_data in review_points:
        user_key = point_data.user
        if user_key in result:
            result[user_key]["review_points"] = point_data.review_points
        else:
            result[user_key] = {"review_points": point_data.review_points}

    for point_data in given_points:
        user_key = point_data.user
        if user_key in result:
            result[user_key]["given_points"] = point_data.given_points
        else:
            result[user_key] = {"given_points": point_data.given_points}

    return result if as_dict else list(result.items())
```

**Returns**: Comprehensive points data for users
**Usage**: Leaderboards and user statistics

---

## Review System

### frappe.social.doctype.energy_point_log.review()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:365`
**Decorator**: `@frappe.whitelist()`

Creates a review (appreciation or criticism) for a document.

**Parameters**:
- `doc` (dict/str): Document being reviewed
- `points` (int): Points to award/deduct
- `to_user` (str): User receiving the review
- `reason` (str): Review reason/comment
- `review_type` (str, optional): "Appreciation" or "Criticism" (default: "Appreciation")

```python
@frappe.whitelist()
def review(doc, points, to_user, reason, review_type="Appreciation"):
    current_review_points = get_energy_points(frappe.session.user).review_points

    doc = doc.as_dict() if hasattr(doc, "as_dict") else frappe._dict(json.loads(doc))

    points = int(points)

    if not current_review_points or current_review_points < abs(points):
        frappe.throw(_("Insufficient review points"))

    if review_type == "Criticism" and points > 0:
        points = -points

    # Create energy point log entry
    energy_point_log = frappe.get_doc({
        "doctype": "Energy Point Log",
        "user": to_user,
        "points": points,
        "type": "Review",
        "reason": reason,
        "reference_doctype": doc.doctype,
        "reference_name": doc.name,
        "rule": f"Manual {review_type}"
    })
    energy_point_log.insert(ignore_permissions=True)

    # Deduct review points from reviewer
    deduct_review_points = frappe.get_doc({
        "doctype": "Energy Point Log",
        "user": frappe.session.user,
        "points": -abs(points),
        "type": "Review",
        "reason": f"Reviewed {to_user}",
        "reference_doctype": doc.doctype,
        "reference_name": doc.name,
        "rule": f"Manual {review_type} Given"
    })
    deduct_review_points.insert(ignore_permissions=True)

    return energy_point_log
```

**Returns**: Created energy point log
**Security**: Validates user has sufficient review points
**Usage**: Peer review system

---

### frappe.social.doctype.energy_point_log.get_reviews()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:425`
**Decorator**: `@frappe.whitelist()`

Retrieves all reviews for a specific document.

**Parameters**:
- `doctype` (str): Document type
- `docname` (str): Document name

```python
@frappe.whitelist()
def get_reviews(doctype, docname):
    return frappe.get_all(
        "Energy Point Log",
        filters={
            "reference_doctype": doctype,
            "reference_name": docname,
            "type": "Review"
        },
        fields=[
            "points", "owner", "user", "reason", "creation",
            "rule", "seen"
        ],
        order_by="creation desc"
    )
```

**Returns**: List of reviews for the document
**Usage**: Displaying document reviews and ratings

---

### frappe.social.doctype.energy_point_log.revert()
**File**: `frappe/social/doctype/energy_point_log/energy_point_log.py:155`
**Decorator**: `@frappe.whitelist()` (method)

Reverts an energy point log entry.

**Parameters**:
- `reason` (str): Reason for reverting
- `ignore_permissions` (bool, optional): Bypass permission checks

```python
@frappe.whitelist()
def revert(self, reason, ignore_permissions=False):
    if not ignore_permissions:
        frappe.only_for("System Manager")

    if self.is_reverted:
        frappe.throw(_("Energy Point Log is already reverted"))

    # Create reversal entry
    revert_log = frappe.copy_doc(self)
    revert_log.points = -self.points
    revert_log.reason = reason
    revert_log.revert_of = self.name
    revert_log.insert()

    # Mark original as reverted
    self.db_set("is_reverted", 1)
    self.db_set("revert_reason", reason)

    return revert_log
```

**Returns**: Reversal log entry
**Security**: System Manager only (unless permissions ignored)
**Usage**: Correcting erroneous point awards

---

## Automatic Point Rules

### Energy Point Rules Configuration
The system supports automatic point allocation based on predefined rules:

```python
# Example automatic rules
ENERGY_POINT_RULES = {
    "Document Creation": {
        "points": 10,
        "conditions": {"owner": "{{user}}", "docstatus": 1}
    },
    "Task Completion": {
        "points": 20,
        "conditions": {"status": "Completed", "assigned_to": "{{user}}"}
    },
    "Issue Resolution": {
        "points": 25,
        "conditions": {"status": "Closed", "resolution_by": "{{user}}"}
    }
}
```

---

## Leaderboard Functions

### Get Top Contributors
```python
@frappe.whitelist()
def get_leaderboard(period="This Month", limit=10):
    """Get top contributors based on energy points"""

    from_date = get_period_start_date(period)

    users = get_user_energy_and_review_points(
        from_date=from_date,
        as_dict=True
    )

    # Sort by total points (energy + review points)
    leaderboard = []
    for user, points in users.items():
        total_points = (points.get("energy_points", 0) +
                       points.get("review_points", 0))
        leaderboard.append({
            "user": user,
            "total_points": total_points,
            "energy_points": points.get("energy_points", 0),
            "review_points": points.get("review_points", 0),
            "given_points": points.get("given_points", 0)
        })

    # Sort by total points descending
    leaderboard.sort(key=lambda x: x["total_points"], reverse=True)

    return leaderboard[:limit]
```

---

## Social Notifications

### Point Award Notifications
```python
def notify_point_award(energy_point_log):
    """Send notification when user receives points"""

    frappe.publish_realtime(
        "energy_point_alert",
        {
            "points": energy_point_log.points,
            "reason": energy_point_log.reason,
            "rule": energy_point_log.rule
        },
        user=energy_point_log.user
    )

    # Send email for significant point awards
    if energy_point_log.points >= 50:
        send_point_award_email(energy_point_log)
```

---

## Achievement System

### Achievement Triggers
```python
def check_achievements(user, energy_points):
    """Check and award achievements based on point milestones"""

    achievements = [
        {"name": "First Steps", "threshold": 10, "badge": "🌟"},
        {"name": "Rising Star", "threshold": 100, "badge": "⭐"},
        {"name": "Super Contributor", "threshold": 500, "badge": "🏆"},
        {"name": "Community Leader", "threshold": 1000, "badge": "👑"}
    ]

    for achievement in achievements:
        if energy_points >= achievement["threshold"]:
            award_achievement(user, achievement)
```

---

## Security Considerations

1. **Point Validation**: Points are validated to prevent negative manipulation
2. **Review Limits**: Users can only spend available review points
3. **Admin Controls**: Point adjustments restricted to System Manager
4. **Audit Trail**: All point transactions are logged and traceable
5. **Anti-Gaming**: Rules prevent point farming and abuse

## Integration Points

- **Document System**: Points awarded for document actions
- **User System**: Integrates with user profiles and permissions
- **Notification System**: Real-time updates for point awards
- **Email System**: Notifications for achievements and reviews
- **Workflow System**: Points can trigger workflow transitions

## Common Usage Patterns

```javascript
// Give appreciation points to user
frappe.call({
    method: 'frappe.social.doctype.energy_point_log.energy_point_log.review',
    args: {
        doc: JSON.stringify({doctype: 'Task', name: 'TASK-001'}),
        points: 10,
        to_user: 'user@example.com',
        reason: 'Great work on completing this task!',
        review_type: 'Appreciation'
    }
});

// Get user's current points
frappe.call({
    method: 'frappe.social.doctype.energy_point_log.energy_point_log.get_energy_points',
    args: {
        user: 'user@example.com'
    },
    callback: function(r) {
        console.log('Energy Points:', r.message.energy_points);
        console.log('Review Points:', r.message.review_points);
    }
});

// Get document reviews
frappe.call({
    method: 'frappe.social.doctype.energy_point_log.energy_point_log.get_reviews',
    args: {
        doctype: 'Task',
        docname: 'TASK-001'
    },
    callback: function(r) {
        console.log('Reviews:', r.message);
    }
});

// Get leaderboard (custom function)
frappe.call({
    method: 'custom_app.social.get_leaderboard',
    args: {
        period: 'This Month',
        limit: 10
    }
});
```

## Point Economy Design

```python
# Point values for different actions
POINT_SYSTEM = {
    "Document Creation": 5,
    "Document Submission": 10,
    "Issue Resolution": 20,
    "Code Review": 15,
    "Training Completion": 25,
    "Helping Others": 10,
    "Bug Report": 5,
    "Feature Suggestion": 15
}

# Review point allocation
REVIEW_POINTS = {
    "Daily Login": 5,
    "Weekly Active": 25,
    "Monthly Milestone": 100,
    "Admin Grant": "unlimited"
}
```

## Gamification Features

1. **Progress Tracking**: Visual progress bars and statistics
2. **Achievement Badges**: Unlockable badges for milestones
3. **Leaderboards**: Competitive rankings with filters
4. **Review System**: Peer appreciation and feedback
5. **Point Economy**: Balanced system preventing inflation
6. **Social Recognition**: Public acknowledgment of contributions