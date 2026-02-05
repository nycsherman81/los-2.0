# Module 09: Communication Hub - API Contract

## Overview

This document defines the REST API endpoints for the Communication Hub module, covering notifications, secure messaging, task management, and webhook integrations.

**Base URL:** `/api/v1`

**Authentication:** All endpoints require a valid JWT token in the Authorization header unless otherwise specified.

---

## Table of Contents

1. [Notifications API](#1-notifications-api)
2. [Notification Preferences API](#2-notification-preferences-api)
3. [Secure Messaging API](#3-secure-messaging-api)
4. [Tasks API](#4-tasks-api)
5. [Webhooks API](#5-webhooks-api)
6. [Templates API](#6-templates-api)

---

## 1. Notifications API

### 1.1 Send Notification

Send a notification through configured channels.

**Endpoint:** `POST /notifications`

**Request Body:**
```json
{
  "template_code": "LOAN_STATUS_CHANGE",
  "recipient": {
    "type": "borrower",
    "id": "uuid",
    "email": "borrower@example.com",
    "phone": "+15551234567",
    "user_id": "uuid"
  },
  "channels": ["email", "sms", "push", "in_app"],
  "context": {
    "loan_application_id": "uuid",
    "entity_type": "loan_application",
    "entity_id": "uuid"
  },
  "variables": {
    "borrower_name": "John Smith",
    "loan_number": "LN-2024-001234",
    "old_status": "Processing",
    "new_status": "Underwriting",
    "loan_officer_name": "Jane Doe",
    "loan_officer_phone": "(555) 123-4567"
  },
  "priority": "normal",
  "scheduling": {
    "send_at": "2024-01-15T10:00:00Z",
    "respect_quiet_hours": true,
    "timezone": "America/New_York"
  },
  "options": {
    "idempotency_key": "unique-key-123",
    "correlation_id": "uuid",
    "track_opens": true,
    "track_clicks": true,
    "attachments": [
      {
        "type": "document",
        "document_id": "uuid"
      },
      {
        "type": "generated",
        "template": "status_summary_pdf",
        "variables": {}
      }
    ]
  },
  "metadata": {
    "source": "loan_status_workflow",
    "workflow_step": "underwriting_started"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "notification_id": "uuid",
    "status": "queued",
    "channels_queued": ["email", "sms", "push", "in_app"],
    "scheduled_at": "2024-01-15T10:00:00Z",
    "estimated_delivery": {
      "email": "2024-01-15T10:00:05Z",
      "sms": "2024-01-15T10:00:02Z",
      "push": "2024-01-15T10:00:01Z",
      "in_app": "2024-01-15T10:00:00Z"
    },
    "idempotency_key": "unique-key-123"
  }
}
```

**Error Response:** `400 Bad Request`
```json
{
  "success": false,
  "error": {
    "code": "INVALID_TEMPLATE",
    "message": "Template 'INVALID_CODE' not found or inactive",
    "details": {
      "template_code": "INVALID_CODE"
    }
  }
}
```

### 1.2 Send Bulk Notifications

Send notifications to multiple recipients.

**Endpoint:** `POST /notifications/bulk`

**Request Body:**
```json
{
  "template_code": "LOAN_MILESTONE_UPDATE",
  "recipients": [
    {
      "recipient": {
        "type": "borrower",
        "id": "uuid-1",
        "email": "borrower1@example.com"
      },
      "variables": {
        "borrower_name": "John Smith",
        "loan_number": "LN-001"
      }
    },
    {
      "recipient": {
        "type": "borrower",
        "id": "uuid-2",
        "email": "borrower2@example.com"
      },
      "variables": {
        "borrower_name": "Jane Doe",
        "loan_number": "LN-002"
      }
    }
  ],
  "channels": ["email"],
  "common_variables": {
    "company_name": "ABC Mortgage",
    "support_phone": "(800) 123-4567"
  },
  "options": {
    "batch_id": "uuid",
    "send_rate_per_second": 10
  }
}
```

**Response:** `202 Accepted`
```json
{
  "success": true,
  "data": {
    "batch_id": "uuid",
    "total_recipients": 2,
    "queued_count": 2,
    "failed_count": 0,
    "notifications": [
      {
        "notification_id": "uuid-1",
        "recipient_id": "uuid-1",
        "status": "queued"
      },
      {
        "notification_id": "uuid-2",
        "recipient_id": "uuid-2",
        "status": "queued"
      }
    ],
    "estimated_completion": "2024-01-15T10:01:00Z"
  }
}
```

### 1.3 Get Notification

Retrieve a specific notification.

**Endpoint:** `GET /notifications/{notification_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "template_code": "LOAN_STATUS_CHANGE",
    "template_name": "Loan Status Change Notification",
    "recipient": {
      "type": "borrower",
      "id": "uuid",
      "email": "borrower@example.com",
      "phone": "+15551234567"
    },
    "context": {
      "loan_application_id": "uuid"
    },
    "channels_requested": ["email", "sms", "push"],
    "channels_sent": ["email", "sms", "push"],
    "subject": "Your Loan Application Has Moved to Underwriting",
    "body_preview": "Dear John Smith, We're pleased to inform you...",
    "priority": "normal",
    "status": "delivered",
    "delivery_status": {
      "email": {
        "status": "delivered",
        "delivered_at": "2024-01-15T10:00:05Z",
        "opened_at": "2024-01-15T10:15:32Z",
        "open_count": 2,
        "clicked_at": "2024-01-15T10:16:45Z",
        "click_count": 1
      },
      "sms": {
        "status": "delivered",
        "delivered_at": "2024-01-15T10:00:03Z"
      },
      "push": {
        "status": "delivered",
        "delivered_at": "2024-01-15T10:00:01Z",
        "opened_at": "2024-01-15T10:05:22Z"
      }
    },
    "variables_used": {
      "borrower_name": "John Smith",
      "loan_number": "LN-2024-001234"
    },
    "created_at": "2024-01-15T09:55:00Z",
    "sent_at": "2024-01-15T10:00:00Z",
    "created_by": {
      "id": "uuid",
      "name": "System"
    },
    "metadata": {}
  }
}
```

### 1.4 List Notifications

Retrieve notification history with filtering.

**Endpoint:** `GET /notifications`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| loan_application_id | uuid | Filter by loan |
| recipient_id | uuid | Filter by recipient |
| recipient_type | string | borrower, loan_officer, etc. |
| template_code | string | Filter by template |
| channel | string | email, sms, push, in_app |
| status | string | pending, sent, delivered, failed |
| priority | string | critical, high, normal, low |
| date_from | datetime | Start date |
| date_to | datetime | End date |
| page | integer | Page number (default: 1) |
| page_size | integer | Items per page (default: 20, max: 100) |
| sort_by | string | created_at, sent_at (default: created_at) |
| sort_order | string | asc, desc (default: desc) |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "uuid",
        "template_code": "LOAN_STATUS_CHANGE",
        "template_name": "Loan Status Change",
        "recipient": {
          "type": "borrower",
          "id": "uuid",
          "email": "borrower@example.com"
        },
        "channels": ["email", "sms"],
        "subject": "Your Loan Has Been Approved!",
        "status": "delivered",
        "delivery_summary": {
          "email": "opened",
          "sms": "delivered"
        },
        "sent_at": "2024-01-15T10:00:00Z",
        "created_at": "2024-01-15T09:55:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 156,
      "total_pages": 8,
      "has_next": true,
      "has_previous": false
    }
  }
}
```

### 1.5 Cancel Notification

Cancel a scheduled notification.

**Endpoint:** `POST /notifications/{notification_id}/cancel`

**Request Body:**
```json
{
  "reason": "Loan status changed before notification was sent"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "notification_id": "uuid",
    "status": "cancelled",
    "cancelled_at": "2024-01-15T09:58:00Z",
    "channels_cancelled": ["email", "sms"],
    "channels_already_sent": ["push"]
  }
}
```

### 1.6 Resend Notification

Resend a failed notification.

**Endpoint:** `POST /notifications/{notification_id}/resend`

**Request Body:**
```json
{
  "channels": ["email"],
  "reason": "Previous delivery bounced, address corrected",
  "override_recipient": {
    "email": "corrected@example.com"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "notification_id": "uuid-new",
    "original_notification_id": "uuid",
    "status": "queued",
    "channels_queued": ["email"]
  }
}
```

### 1.7 Get Notification Statistics

Get aggregated notification statistics.

**Endpoint:** `GET /notifications/statistics`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| loan_application_id | uuid | Filter by loan |
| date_from | datetime | Start date |
| date_to | datetime | End date |
| group_by | string | day, week, month, template, channel |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "period": {
      "from": "2024-01-01T00:00:00Z",
      "to": "2024-01-31T23:59:59Z"
    },
    "summary": {
      "total_sent": 15420,
      "total_delivered": 14890,
      "total_opened": 8245,
      "total_clicked": 2156,
      "total_bounced": 312,
      "total_failed": 218,
      "delivery_rate": 0.966,
      "open_rate": 0.554,
      "click_rate": 0.140
    },
    "by_channel": {
      "email": {
        "sent": 8540,
        "delivered": 8230,
        "opened": 5420,
        "clicked": 1890,
        "bounced": 210,
        "delivery_rate": 0.964,
        "open_rate": 0.659,
        "click_rate": 0.230
      },
      "sms": {
        "sent": 4200,
        "delivered": 4150,
        "failed": 50,
        "delivery_rate": 0.988
      },
      "push": {
        "sent": 2680,
        "delivered": 2510,
        "opened": 1825,
        "delivery_rate": 0.937,
        "open_rate": 0.727
      }
    },
    "by_template": [
      {
        "template_code": "LOAN_STATUS_CHANGE",
        "sent": 2450,
        "delivered": 2380,
        "open_rate": 0.72
      }
    ]
  }
}
```

---

## 2. Notification Preferences API

### 2.1 Get User Preferences

Retrieve notification preferences for a user.

**Endpoint:** `GET /users/{user_id}/notification-preferences`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "notifications_enabled": true,
    "channel_preferences": {
      "email": {
        "enabled": true,
        "address": "user@example.com",
        "verified": true
      },
      "sms": {
        "enabled": true,
        "phone": "+15551234567",
        "verified": true
      },
      "push": {
        "enabled": true,
        "devices": 2
      },
      "in_app": {
        "enabled": true
      }
    },
    "quiet_hours": {
      "enabled": true,
      "start": "22:00",
      "end": "08:00",
      "timezone": "America/New_York",
      "days": [0, 1, 2, 3, 4, 5, 6],
      "allow_critical": true
    },
    "digest": {
      "enabled": false,
      "frequency": null,
      "time": null
    },
    "category_preferences": {
      "loan_status": {
        "email": true,
        "sms": true,
        "push": true,
        "in_app": true
      },
      "document_request": {
        "email": true,
        "sms": false,
        "push": true,
        "in_app": true
      },
      "task_assignment": {
        "email": true,
        "sms": false,
        "push": true,
        "in_app": true
      },
      "marketing": {
        "email": false,
        "sms": false,
        "push": false,
        "in_app": false
      }
    },
    "language": "en",
    "updated_at": "2024-01-10T14:30:00Z"
  }
}
```

### 2.2 Update User Preferences

Update notification preferences.

**Endpoint:** `PUT /users/{user_id}/notification-preferences`

**Request Body:**
```json
{
  "notifications_enabled": true,
  "channel_preferences": {
    "email": {
      "enabled": true
    },
    "sms": {
      "enabled": false
    }
  },
  "quiet_hours": {
    "enabled": true,
    "start": "21:00",
    "end": "09:00",
    "timezone": "America/Los_Angeles",
    "days": [0, 6],
    "allow_critical": true
  },
  "category_preferences": {
    "marketing": {
      "email": false,
      "sms": false,
      "push": false,
      "in_app": false
    }
  },
  "language": "es"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "updated_fields": ["channel_preferences", "quiet_hours", "category_preferences", "language"],
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

### 2.3 Unsubscribe

Process unsubscribe request (can be called without auth via token).

**Endpoint:** `POST /notifications/unsubscribe`

**Request Body:**
```json
{
  "token": "unsubscribe-token-from-email",
  "channel": "email",
  "category": "marketing",
  "reason": "Too many emails",
  "feedback": "I only want important updates"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "message": "Successfully unsubscribed from marketing emails",
    "channel": "email",
    "category": "marketing",
    "resubscribe_url": "https://app.example.com/preferences"
  }
}
```

### 2.4 Register Device Token

Register a device for push notifications.

**Endpoint:** `POST /users/{user_id}/devices`

**Request Body:**
```json
{
  "token": "fcm-or-apns-device-token",
  "token_type": "fcm",
  "device": {
    "id": "unique-device-id",
    "name": "John's iPhone",
    "model": "iPhone 14 Pro",
    "os": "ios",
    "os_version": "17.2",
    "app_version": "2.1.0"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "device_id": "uuid",
    "registered": true,
    "notifications_enabled": true
  }
}
```

### 2.5 Remove Device Token

Remove a device from push notifications.

**Endpoint:** `DELETE /users/{user_id}/devices/{device_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "device_id": "uuid",
    "removed": true
  }
}
```

---

## 3. Secure Messaging API

### 3.1 Create Message Thread

Create a new secure message thread.

**Endpoint:** `POST /messages/threads`

**Request Body:**
```json
{
  "subject": "Question about required documents",
  "thread_type": "inquiry",
  "priority": "normal",
  "context": {
    "loan_application_id": "uuid"
  },
  "participants": [
    {
      "user_id": "uuid",
      "role": "owner"
    },
    {
      "user_id": "uuid",
      "role": "participant"
    }
  ],
  "initial_message": {
    "body": "Hi, I have a question about the income documentation requirements...",
    "body_format": "plain"
  },
  "tags": ["documents", "income"]
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "thread": {
      "id": "uuid",
      "thread_number": "THR-20240115-A1B2C3",
      "subject": "Question about required documents",
      "thread_type": "inquiry",
      "priority": "normal",
      "status": "active",
      "context": {
        "loan_application_id": "uuid",
        "loan_number": "LN-2024-001234"
      },
      "participants": [
        {
          "id": "uuid",
          "user_id": "uuid",
          "name": "John Smith",
          "role": "owner",
          "participant_type": "borrower"
        },
        {
          "id": "uuid",
          "user_id": "uuid",
          "name": "Jane Doe",
          "role": "participant",
          "participant_type": "loan_officer"
        }
      ],
      "message_count": 1,
      "created_at": "2024-01-15T10:00:00Z",
      "created_by": {
        "id": "uuid",
        "name": "John Smith"
      }
    },
    "message": {
      "id": "uuid",
      "message_number": 1,
      "body": "Hi, I have a question about the income documentation requirements...",
      "sender": {
        "id": "uuid",
        "name": "John Smith",
        "type": "borrower"
      },
      "created_at": "2024-01-15T10:00:00Z"
    }
  }
}
```

### 3.2 List Message Threads

Get list of message threads for the current user.

**Endpoint:** `GET /messages/threads`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| loan_application_id | uuid | Filter by loan |
| status | string | active, archived, closed |
| thread_type | string | conversation, support, etc. |
| unread_only | boolean | Only threads with unread messages |
| participant_id | uuid | Threads with specific participant |
| search | string | Search in subject and messages |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "threads": [
      {
        "id": "uuid",
        "thread_number": "THR-20240115-A1B2C3",
        "subject": "Question about required documents",
        "thread_type": "inquiry",
        "priority": "normal",
        "status": "active",
        "context": {
          "loan_application_id": "uuid",
          "loan_number": "LN-2024-001234",
          "borrower_name": "John Smith"
        },
        "participant_count": 2,
        "participants_preview": [
          {
            "name": "John Smith",
            "type": "borrower",
            "avatar_url": null
          },
          {
            "name": "Jane Doe",
            "type": "loan_officer",
            "avatar_url": "https://..."
          }
        ],
        "message_count": 5,
        "unread_count": 2,
        "last_message": {
          "preview": "Thank you for clarifying. I'll upload the documents...",
          "sender_name": "John Smith",
          "sent_at": "2024-01-15T14:30:00Z"
        },
        "created_at": "2024-01-15T10:00:00Z",
        "updated_at": "2024-01-15T14:30:00Z"
      }
    ],
    "summary": {
      "total_threads": 45,
      "unread_threads": 3,
      "total_unread_messages": 7
    },
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 45,
      "total_pages": 3
    }
  }
}
```

### 3.3 Get Message Thread

Retrieve a specific thread with messages.

**Endpoint:** `GET /messages/threads/{thread_id}`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| include_messages | boolean | Include messages (default: true) |
| messages_limit | integer | Limit messages returned (default: 50) |
| messages_before | uuid | Messages before this ID (pagination) |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "thread": {
      "id": "uuid",
      "thread_number": "THR-20240115-A1B2C3",
      "subject": "Question about required documents",
      "thread_type": "inquiry",
      "priority": "normal",
      "status": "active",
      "context": {
        "loan_application_id": "uuid",
        "loan_number": "LN-2024-001234",
        "property_address": "123 Main St, Anytown, ST 12345"
      },
      "participants": [
        {
          "id": "uuid",
          "user_id": "uuid",
          "name": "John Smith",
          "email": "john@example.com",
          "role": "owner",
          "participant_type": "borrower",
          "can_reply": true,
          "last_read_at": "2024-01-15T14:35:00Z",
          "unread_count": 0
        },
        {
          "id": "uuid",
          "user_id": "uuid",
          "name": "Jane Doe",
          "email": "jane@mortgage.com",
          "role": "participant",
          "participant_type": "loan_officer",
          "can_reply": true,
          "last_read_at": "2024-01-15T14:00:00Z",
          "unread_count": 1
        }
      ],
      "message_count": 5,
      "created_at": "2024-01-15T10:00:00Z",
      "created_by": {
        "id": "uuid",
        "name": "John Smith"
      }
    },
    "messages": [
      {
        "id": "uuid",
        "message_number": 1,
        "body": "Hi, I have a question about the income documentation requirements...",
        "body_html": null,
        "body_format": "plain",
        "message_type": "message",
        "sender": {
          "id": "uuid",
          "name": "John Smith",
          "type": "borrower",
          "avatar_url": null
        },
        "reply_to": null,
        "has_attachments": false,
        "attachments": [],
        "is_edited": false,
        "read_by": [
          {
            "user_id": "uuid",
            "name": "Jane Doe",
            "read_at": "2024-01-15T10:05:00Z"
          }
        ],
        "created_at": "2024-01-15T10:00:00Z"
      },
      {
        "id": "uuid",
        "message_number": 2,
        "body": "Hi John, Great question! For income verification, we need...",
        "message_type": "message",
        "sender": {
          "id": "uuid",
          "name": "Jane Doe",
          "type": "loan_officer",
          "avatar_url": "https://..."
        },
        "has_attachments": true,
        "attachments": [
          {
            "id": "uuid",
            "filename": "income_requirements.pdf",
            "mime_type": "application/pdf",
            "size_bytes": 245000,
            "download_url": "/api/v1/messages/attachments/uuid/download"
          }
        ],
        "created_at": "2024-01-15T10:15:00Z"
      }
    ],
    "has_more_messages": false
  }
}
```

### 3.4 Send Message

Send a message in an existing thread.

**Endpoint:** `POST /messages/threads/{thread_id}/messages`

**Request Body:**
```json
{
  "body": "Thank you for the clarification! I have uploaded the requested documents.",
  "body_format": "plain",
  "reply_to_message_id": "uuid",
  "attachments": [
    {
      "upload_id": "uuid"
    }
  ],
  "mentions": [
    {
      "user_id": "uuid",
      "position": 25
    }
  ]
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "message": {
      "id": "uuid",
      "message_number": 6,
      "body": "Thank you for the clarification! I have uploaded the requested documents.",
      "body_format": "plain",
      "sender": {
        "id": "uuid",
        "name": "John Smith",
        "type": "borrower"
      },
      "reply_to": {
        "message_id": "uuid",
        "preview": "For income verification, we need..."
      },
      "has_attachments": true,
      "attachments": [
        {
          "id": "uuid",
          "filename": "pay_stubs.pdf",
          "mime_type": "application/pdf",
          "size_bytes": 1245000
        }
      ],
      "created_at": "2024-01-15T14:30:00Z"
    },
    "notifications_sent": {
      "count": 1,
      "recipients": ["Jane Doe"]
    }
  }
}
```

### 3.5 Upload Message Attachment

Upload an attachment for a message.

**Endpoint:** `POST /messages/threads/{thread_id}/attachments`

**Request:** `multipart/form-data`
- `file`: File to upload
- `description` (optional): File description

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "upload_id": "uuid",
    "filename": "document.pdf",
    "original_filename": "my document.pdf",
    "mime_type": "application/pdf",
    "size_bytes": 1245000,
    "status": "processing",
    "virus_scan_status": "pending",
    "expires_at": "2024-01-15T15:30:00Z"
  }
}
```

### 3.6 Download Attachment

Download a message attachment.

**Endpoint:** `GET /messages/attachments/{attachment_id}/download`

**Response:** `200 OK` (binary file with appropriate headers)

### 3.7 Mark Thread as Read

Mark all messages in a thread as read.

**Endpoint:** `POST /messages/threads/{thread_id}/read`

**Request Body:**
```json
{
  "up_to_message_id": "uuid"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "thread_id": "uuid",
    "messages_marked_read": 3,
    "read_at": "2024-01-15T14:35:00Z"
  }
}
```

### 3.8 Add Thread Participant

Add a participant to a thread.

**Endpoint:** `POST /messages/threads/{thread_id}/participants`

**Request Body:**
```json
{
  "user_id": "uuid",
  "role": "participant",
  "notify": true,
  "include_history": true
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "participant": {
      "id": "uuid",
      "user_id": "uuid",
      "name": "Mike Johnson",
      "role": "participant",
      "participant_type": "processor",
      "added_at": "2024-01-15T15:00:00Z"
    }
  }
}
```

### 3.9 Close Thread

Close a message thread.

**Endpoint:** `POST /messages/threads/{thread_id}/close`

**Request Body:**
```json
{
  "reason": "Issue resolved",
  "allow_reopen": true
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "thread_id": "uuid",
    "status": "closed",
    "closed_at": "2024-01-15T16:00:00Z",
    "closed_by": {
      "id": "uuid",
      "name": "Jane Doe"
    }
  }
}
```

### 3.10 Get Unread Count

Get unread message count for the current user.

**Endpoint:** `GET /messages/unread-count`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "total_unread_threads": 5,
    "total_unread_messages": 12,
    "by_context": {
      "loans": [
        {
          "loan_application_id": "uuid",
          "loan_number": "LN-2024-001234",
          "unread_count": 3
        }
      ]
    }
  }
}
```

---

## 4. Tasks API

### 4.1 Create Task

Create a new task.

**Endpoint:** `POST /tasks`

**Request Body:**
```json
{
  "title": "Review Income Documentation",
  "description": "Review borrower's submitted income documents for accuracy and completeness",
  "instructions": "1. Verify all required documents are present\n2. Check dates are within acceptable range\n3. Confirm income amounts match application",
  "task_type": "document_review",
  "category": "underwriting",
  "priority": "high",
  "context": {
    "loan_application_id": "uuid",
    "entity_type": "document_package",
    "entity_id": "uuid"
  },
  "assignments": [
    {
      "user_id": "uuid",
      "is_primary": true
    },
    {
      "team_id": "uuid"
    }
  ],
  "due_date": "2024-01-17",
  "due_datetime": "2024-01-17T17:00:00Z",
  "sla_rule_id": "uuid",
  "checklist": [
    {
      "title": "Verify all W-2s present",
      "is_required": true
    },
    {
      "title": "Check pay stub dates",
      "is_required": true
    },
    {
      "title": "Confirm bank statements complete",
      "is_required": true
    }
  ],
  "depends_on_task_ids": ["uuid-1"],
  "related_document_ids": ["uuid-doc-1", "uuid-doc-2"],
  "tags": ["income", "urgent"],
  "custom_fields": {
    "review_type": "full",
    "risk_level": "standard"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "uuid",
      "task_number": "TSK-20240115-X7Y8Z9",
      "title": "Review Income Documentation",
      "description": "Review borrower's submitted income documents for accuracy and completeness",
      "task_type": "document_review",
      "category": "underwriting",
      "priority": "high",
      "status": "assigned",
      "context": {
        "loan_application_id": "uuid",
        "loan_number": "LN-2024-001234",
        "borrower_name": "John Smith"
      },
      "assignments": [
        {
          "id": "uuid",
          "user": {
            "id": "uuid",
            "name": "Mike Johnson"
          },
          "is_primary": true,
          "status": "active"
        }
      ],
      "due_date": "2024-01-17",
      "due_datetime": "2024-01-17T17:00:00Z",
      "sla": {
        "deadline": "2024-01-17T17:00:00Z",
        "status": "on_track",
        "hours_remaining": 48
      },
      "checklist": {
        "total": 3,
        "completed": 0,
        "items": [
          {
            "id": "uuid",
            "title": "Verify all W-2s present",
            "is_completed": false,
            "is_required": true
          }
        ]
      },
      "created_at": "2024-01-15T10:00:00Z",
      "created_by": {
        "id": "uuid",
        "name": "Jane Doe"
      }
    },
    "notifications_sent": {
      "count": 1,
      "recipients": ["Mike Johnson"]
    }
  }
}
```

### 4.2 List Tasks

Get list of tasks with filtering.

**Endpoint:** `GET /tasks`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| loan_application_id | uuid | Filter by loan |
| assigned_to | uuid | Filter by assignee |
| created_by | uuid | Filter by creator |
| task_type | string | document_review, approval, etc. |
| status | string | pending, assigned, in_progress, etc. |
| priority | string | low, normal, high, critical |
| due_before | datetime | Tasks due before date |
| due_after | datetime | Tasks due after date |
| sla_status | string | on_track, at_risk, breached |
| include_completed | boolean | Include completed tasks |
| search | string | Search in title/description |
| page | integer | Page number |
| page_size | integer | Items per page |
| sort_by | string | due_datetime, priority, created_at |
| sort_order | string | asc, desc |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "tasks": [
      {
        "id": "uuid",
        "task_number": "TSK-20240115-X7Y8Z9",
        "title": "Review Income Documentation",
        "task_type": "document_review",
        "priority": "high",
        "status": "in_progress",
        "context": {
          "loan_application_id": "uuid",
          "loan_number": "LN-2024-001234",
          "borrower_name": "John Smith"
        },
        "primary_assignee": {
          "id": "uuid",
          "name": "Mike Johnson"
        },
        "due_datetime": "2024-01-17T17:00:00Z",
        "sla": {
          "status": "on_track",
          "deadline": "2024-01-17T17:00:00Z"
        },
        "progress": {
          "percentage": 33,
          "checklist": "1/3"
        },
        "created_at": "2024-01-15T10:00:00Z"
      }
    ],
    "summary": {
      "total_tasks": 45,
      "by_status": {
        "pending": 5,
        "assigned": 10,
        "in_progress": 20,
        "completed": 10
      },
      "by_sla": {
        "on_track": 30,
        "at_risk": 10,
        "breached": 5
      }
    },
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 45,
      "total_pages": 3
    }
  }
}
```

### 4.3 Get Task

Retrieve a specific task.

**Endpoint:** `GET /tasks/{task_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "uuid",
      "task_number": "TSK-20240115-X7Y8Z9",
      "title": "Review Income Documentation",
      "description": "Review borrower's submitted income documents for accuracy and completeness",
      "instructions": "1. Verify all required documents are present...",
      "task_type": "document_review",
      "category": "underwriting",
      "priority": "high",
      "status": "in_progress",
      "progress_percentage": 33,
      "context": {
        "loan_application_id": "uuid",
        "loan_number": "LN-2024-001234",
        "borrower_name": "John Smith",
        "property_address": "123 Main St"
      },
      "assignments": [
        {
          "id": "uuid",
          "user": {
            "id": "uuid",
            "name": "Mike Johnson",
            "email": "mike@mortgage.com",
            "avatar_url": "https://..."
          },
          "is_primary": true,
          "assignment_type": "assigned",
          "assigned_by": {
            "id": "uuid",
            "name": "Jane Doe"
          },
          "assigned_at": "2024-01-15T10:00:00Z",
          "acknowledged": true,
          "acknowledged_at": "2024-01-15T10:05:00Z",
          "started_at": "2024-01-15T10:30:00Z",
          "time_spent_minutes": 45,
          "status": "active"
        }
      ],
      "due_date": "2024-01-17",
      "due_datetime": "2024-01-17T17:00:00Z",
      "sla": {
        "rule_id": "uuid",
        "rule_name": "Standard Document Review SLA",
        "deadline": "2024-01-17T17:00:00Z",
        "status": "on_track",
        "hours_remaining": 46,
        "warning_threshold_hours": 8
      },
      "checklist": {
        "total": 3,
        "completed": 1,
        "items": [
          {
            "id": "uuid",
            "order": 1,
            "title": "Verify all W-2s present",
            "is_completed": true,
            "completed_at": "2024-01-15T11:00:00Z",
            "completed_by": {
              "id": "uuid",
              "name": "Mike Johnson"
            },
            "is_required": true
          },
          {
            "id": "uuid",
            "order": 2,
            "title": "Check pay stub dates",
            "is_completed": false,
            "is_required": true
          },
          {
            "id": "uuid",
            "order": 3,
            "title": "Confirm bank statements complete",
            "is_completed": false,
            "is_required": true
          }
        ]
      },
      "dependencies": {
        "depends_on": [],
        "blocking": [
          {
            "task_id": "uuid",
            "task_number": "TSK-20240115-ABC123",
            "title": "Final Underwriting Review"
          }
        ]
      },
      "related_documents": [
        {
          "id": "uuid",
          "name": "W-2 2023",
          "type": "w2",
          "status": "verified"
        }
      ],
      "thread_id": "uuid",
      "comment_count": 3,
      "tags": ["income", "urgent"],
      "custom_fields": {
        "review_type": "full",
        "risk_level": "standard"
      },
      "created_at": "2024-01-15T10:00:00Z",
      "created_by": {
        "id": "uuid",
        "name": "Jane Doe"
      },
      "updated_at": "2024-01-15T11:30:00Z"
    }
  }
}
```

### 4.4 Update Task

Update task details.

**Endpoint:** `PATCH /tasks/{task_id}`

**Request Body:**
```json
{
  "title": "Review Income Documentation - Updated",
  "priority": "critical",
  "due_datetime": "2024-01-16T17:00:00Z",
  "status": "in_progress",
  "progress_percentage": 50,
  "tags": ["income", "urgent", "escalated"]
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "uuid",
      "task_number": "TSK-20240115-X7Y8Z9",
      "title": "Review Income Documentation - Updated",
      "priority": "critical",
      "status": "in_progress",
      "updated_at": "2024-01-15T12:00:00Z"
    },
    "changes": [
      {
        "field": "title",
        "old_value": "Review Income Documentation",
        "new_value": "Review Income Documentation - Updated"
      },
      {
        "field": "priority",
        "old_value": "high",
        "new_value": "critical"
      }
    ]
  }
}
```

### 4.5 Assign Task

Assign or reassign a task.

**Endpoint:** `POST /tasks/{task_id}/assign`

**Request Body:**
```json
{
  "assignments": [
    {
      "user_id": "uuid",
      "is_primary": true,
      "reason": "Specialized in income verification"
    }
  ],
  "remove_existing": false,
  "notify": true
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "task_id": "uuid",
    "assignments": [
      {
        "id": "uuid",
        "user": {
          "id": "uuid",
          "name": "Sarah Wilson"
        },
        "is_primary": true,
        "assigned_at": "2024-01-15T12:30:00Z"
      }
    ],
    "notifications_sent": {
      "count": 1,
      "recipients": ["Sarah Wilson"]
    }
  }
}
```

### 4.6 Update Task Status

Change task status with tracking.

**Endpoint:** `POST /tasks/{task_id}/status`

**Request Body:**
```json
{
  "status": "completed",
  "completion_notes": "All documents verified and approved",
  "completion_outcome": "completed",
  "time_spent_minutes": 90
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "task_id": "uuid",
    "previous_status": "in_progress",
    "new_status": "completed",
    "completed_at": "2024-01-15T14:00:00Z",
    "completed_by": {
      "id": "uuid",
      "name": "Mike Johnson"
    },
    "dependent_tasks_unblocked": [
      {
        "task_id": "uuid",
        "task_number": "TSK-20240115-ABC123",
        "title": "Final Underwriting Review"
      }
    ]
  }
}
```

### 4.7 Update Checklist Item

Update a checklist item status.

**Endpoint:** `PATCH /tasks/{task_id}/checklist/{item_id}`

**Request Body:**
```json
{
  "is_completed": true
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "item": {
      "id": "uuid",
      "title": "Check pay stub dates",
      "is_completed": true,
      "completed_at": "2024-01-15T13:00:00Z",
      "completed_by": {
        "id": "uuid",
        "name": "Mike Johnson"
      }
    },
    "task_progress": {
      "checklist_completed": 2,
      "checklist_total": 3,
      "progress_percentage": 66
    }
  }
}
```

### 4.8 Add Task Comment

Add a comment to a task.

**Endpoint:** `POST /tasks/{task_id}/comments`

**Request Body:**
```json
{
  "body": "Found a discrepancy in the W-2 amounts. Need to verify with borrower.",
  "comment_type": "comment",
  "visibility": "all",
  "mentions": [
    {
      "user_id": "uuid"
    }
  ],
  "attachments": [
    {
      "upload_id": "uuid"
    }
  ]
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "comment": {
      "id": "uuid",
      "body": "Found a discrepancy in the W-2 amounts. Need to verify with borrower.",
      "comment_type": "comment",
      "author": {
        "id": "uuid",
        "name": "Mike Johnson"
      },
      "visibility": "all",
      "mentions": [
        {
          "user_id": "uuid",
          "name": "Jane Doe"
        }
      ],
      "has_attachments": true,
      "created_at": "2024-01-15T13:30:00Z"
    }
  }
}
```

### 4.9 List Task Comments

Get comments for a task.

**Endpoint:** `GET /tasks/{task_id}/comments`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| comment_type | string | comment, status_change, etc. |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "comments": [
      {
        "id": "uuid",
        "body": "Task assigned to Mike Johnson",
        "comment_type": "assignment",
        "author": {
          "id": "uuid",
          "name": "System"
        },
        "assignment_change": {
          "type": "assigned",
          "user_name": "Mike Johnson"
        },
        "created_at": "2024-01-15T10:00:00Z"
      },
      {
        "id": "uuid",
        "body": "Found a discrepancy in the W-2 amounts...",
        "comment_type": "comment",
        "author": {
          "id": "uuid",
          "name": "Mike Johnson"
        },
        "visibility": "all",
        "created_at": "2024-01-15T13:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 5
    }
  }
}
```

### 4.10 Escalate Task

Escalate a task to a higher level.

**Endpoint:** `POST /tasks/{task_id}/escalate`

**Request Body:**
```json
{
  "escalate_to": "uuid",
  "reason": "Complex income calculation requires senior review",
  "priority_override": "critical"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "task_id": "uuid",
    "status": "escalated",
    "escalation_level": 1,
    "escalated_to": {
      "id": "uuid",
      "name": "Senior Underwriter"
    },
    "escalated_at": "2024-01-15T14:00:00Z",
    "previous_priority": "high",
    "new_priority": "critical"
  }
}
```

### 4.11 Get My Tasks

Get tasks assigned to the current user.

**Endpoint:** `GET /tasks/my-tasks`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status |
| due_today | boolean | Tasks due today |
| overdue | boolean | Overdue tasks only |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "tasks": [...],
    "summary": {
      "total_assigned": 15,
      "due_today": 3,
      "overdue": 1,
      "in_progress": 5,
      "sla_at_risk": 2
    },
    "pagination": {...}
  }
}
```

---

## 5. Webhooks API

### 5.1 Register Webhook Endpoint

Register a new webhook endpoint.

**Endpoint:** `POST /webhooks/endpoints`

**Request Body:**
```json
{
  "name": "Loan Status Webhook",
  "description": "Receive notifications when loan status changes",
  "url": "https://partner.example.com/webhooks/loan-status",
  "http_method": "POST",
  "content_type": "application/json",
  "authentication": {
    "type": "hmac",
    "config": {
      "algorithm": "sha256",
      "header_name": "X-Webhook-Signature"
    }
  },
  "subscribed_events": [
    "loan.status_changed",
    "loan.created",
    "loan.submitted",
    "document.uploaded",
    "document.verified"
  ],
  "event_filters": {
    "loan_types": ["conventional", "fha"],
    "statuses": ["submitted", "approved", "denied"]
  },
  "delivery_settings": {
    "timeout_seconds": 30,
    "max_retries": 5,
    "retry_backoff_type": "exponential"
  },
  "rate_limiting": {
    "per_minute": 60,
    "per_hour": 1000
  },
  "batching": {
    "enabled": false
  },
  "custom_headers": {
    "X-Partner-ID": "partner-123"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "endpoint": {
      "id": "uuid",
      "name": "Loan Status Webhook",
      "url": "https://partner.example.com/webhooks/loan-status",
      "status": "active",
      "subscribed_events": [
        "loan.status_changed",
        "loan.created",
        "loan.submitted",
        "document.uploaded",
        "document.verified"
      ],
      "authentication": {
        "type": "hmac",
        "header_name": "X-Webhook-Signature"
      },
      "signing_secret": "whsec_xxxxxxxxxxxxxxxxxxxx",
      "created_at": "2024-01-15T10:00:00Z"
    },
    "test_url": "https://api.example.com/webhooks/endpoints/uuid/test"
  }
}
```

### 5.2 List Webhook Endpoints

Get all registered webhook endpoints.

**Endpoint:** `GET /webhooks/endpoints`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | active, paused, disabled |
| event_type | string | Filter by subscribed event |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoints": [
      {
        "id": "uuid",
        "name": "Loan Status Webhook",
        "url": "https://partner.example.com/webhooks/loan-status",
        "status": "active",
        "subscribed_events": ["loan.status_changed", "loan.created"],
        "authentication_type": "hmac",
        "health": {
          "status": "healthy",
          "last_success_at": "2024-01-15T14:30:00Z",
          "success_rate_24h": 0.98,
          "avg_response_time_ms": 245
        },
        "stats": {
          "total_deliveries": 1524,
          "successful_deliveries": 1493,
          "failed_deliveries": 31
        },
        "created_at": "2024-01-01T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 5
    }
  }
}
```

### 5.3 Get Webhook Endpoint

Retrieve a specific webhook endpoint.

**Endpoint:** `GET /webhooks/endpoints/{endpoint_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint": {
      "id": "uuid",
      "name": "Loan Status Webhook",
      "description": "Receive notifications when loan status changes",
      "url": "https://partner.example.com/webhooks/loan-status",
      "http_method": "POST",
      "content_type": "application/json",
      "status": "active",
      "subscribed_events": [
        "loan.status_changed",
        "loan.created",
        "loan.submitted",
        "document.uploaded",
        "document.verified"
      ],
      "event_filters": {
        "loan_types": ["conventional", "fha"]
      },
      "authentication": {
        "type": "hmac",
        "algorithm": "sha256",
        "header_name": "X-Webhook-Signature"
      },
      "delivery_settings": {
        "timeout_seconds": 30,
        "max_retries": 5,
        "retry_backoff_type": "exponential",
        "retry_intervals": [60, 300, 900, 3600, 7200]
      },
      "rate_limiting": {
        "per_minute": 60,
        "per_hour": 1000
      },
      "custom_headers": {
        "X-Partner-ID": "partner-123"
      },
      "circuit_breaker": {
        "enabled": true,
        "threshold": 10,
        "status": "closed",
        "consecutive_failures": 0
      },
      "health": {
        "status": "healthy",
        "last_success_at": "2024-01-15T14:30:00Z",
        "last_failure_at": "2024-01-14T08:15:00Z",
        "success_rate_24h": 0.98,
        "avg_response_time_ms": 245
      },
      "stats": {
        "total_deliveries": 1524,
        "successful_deliveries": 1493,
        "failed_deliveries": 31,
        "total_events": 1524
      },
      "created_at": "2024-01-01T10:00:00Z",
      "updated_at": "2024-01-15T10:00:00Z"
    }
  }
}
```

### 5.4 Update Webhook Endpoint

Update an existing webhook endpoint.

**Endpoint:** `PATCH /webhooks/endpoints/{endpoint_id}`

**Request Body:**
```json
{
  "name": "Loan Status Webhook - Updated",
  "subscribed_events": [
    "loan.status_changed",
    "loan.created",
    "loan.submitted",
    "loan.approved",
    "loan.denied"
  ],
  "delivery_settings": {
    "timeout_seconds": 60,
    "max_retries": 10
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint": {
      "id": "uuid",
      "name": "Loan Status Webhook - Updated",
      "updated_at": "2024-01-15T15:00:00Z"
    }
  }
}
```

### 5.5 Delete Webhook Endpoint

Delete a webhook endpoint.

**Endpoint:** `DELETE /webhooks/endpoints/{endpoint_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint_id": "uuid",
    "deleted": true,
    "pending_deliveries_cancelled": 5
  }
}
```

### 5.6 Rotate Signing Secret

Rotate the webhook signing secret.

**Endpoint:** `POST /webhooks/endpoints/{endpoint_id}/rotate-secret`

**Request Body:**
```json
{
  "expire_previous_after_hours": 24
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint_id": "uuid",
    "new_signing_secret": "whsec_yyyyyyyyyyyyyyyyyyyy",
    "previous_secret_expires_at": "2024-01-16T15:00:00Z"
  }
}
```

### 5.7 Test Webhook Endpoint

Send a test webhook to verify endpoint configuration.

**Endpoint:** `POST /webhooks/endpoints/{endpoint_id}/test`

**Request Body:**
```json
{
  "event_type": "loan.status_changed",
  "sample_payload": {
    "loan_id": "test-uuid",
    "old_status": "processing",
    "new_status": "underwriting"
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "test_id": "uuid",
    "delivery": {
      "status": "delivered",
      "response_status_code": 200,
      "response_time_ms": 234,
      "response_body": "{\"received\": true}"
    },
    "request": {
      "url": "https://partner.example.com/webhooks/loan-status",
      "method": "POST",
      "headers": {
        "Content-Type": "application/json",
        "X-Webhook-Signature": "sha256=...",
        "X-Webhook-ID": "test-uuid"
      },
      "body": {
        "event_type": "loan.status_changed",
        "event_id": "test-uuid",
        "timestamp": "2024-01-15T15:00:00Z",
        "data": {...}
      }
    }
  }
}
```

### 5.8 Pause/Resume Webhook Endpoint

Pause or resume webhook delivery.

**Endpoint:** `POST /webhooks/endpoints/{endpoint_id}/pause`

**Request Body:**
```json
{
  "reason": "Scheduled maintenance"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint_id": "uuid",
    "status": "paused",
    "paused_at": "2024-01-15T15:00:00Z"
  }
}
```

**Endpoint:** `POST /webhooks/endpoints/{endpoint_id}/resume`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "endpoint_id": "uuid",
    "status": "active",
    "resumed_at": "2024-01-15T18:00:00Z",
    "queued_events_count": 45
  }
}
```

### 5.9 List Webhook Deliveries

Get delivery history for an endpoint.

**Endpoint:** `GET /webhooks/endpoints/{endpoint_id}/deliveries`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| event_type | string | Filter by event type |
| status | string | delivered, failed, retrying |
| date_from | datetime | Start date |
| date_to | datetime | End date |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "deliveries": [
      {
        "id": "uuid",
        "event_type": "loan.status_changed",
        "event_id": "uuid",
        "status": "delivered",
        "attempt_number": 1,
        "request": {
          "timestamp": "2024-01-15T14:30:00Z"
        },
        "response": {
          "status_code": 200,
          "time_ms": 234
        },
        "created_at": "2024-01-15T14:30:00Z"
      },
      {
        "id": "uuid",
        "event_type": "document.uploaded",
        "event_id": "uuid",
        "status": "failed",
        "attempt_number": 3,
        "request": {
          "timestamp": "2024-01-15T14:25:00Z"
        },
        "response": {
          "status_code": 500,
          "time_ms": 5034
        },
        "error": {
          "type": "http_error",
          "message": "Internal Server Error"
        },
        "next_retry_at": "2024-01-15T15:25:00Z",
        "created_at": "2024-01-15T14:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 156
    }
  }
}
```

### 5.10 Get Webhook Delivery

Get details of a specific delivery.

**Endpoint:** `GET /webhooks/deliveries/{delivery_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "delivery": {
      "id": "uuid",
      "endpoint_id": "uuid",
      "event_type": "loan.status_changed",
      "event_id": "uuid",
      "event_timestamp": "2024-01-15T14:29:55Z",
      "status": "delivered",
      "attempt_number": 1,
      "max_attempts": 5,
      "request": {
        "url": "https://partner.example.com/webhooks/loan-status",
        "method": "POST",
        "headers": {
          "Content-Type": "application/json",
          "X-Webhook-Signature": "sha256=...",
          "X-Webhook-ID": "uuid",
          "X-Webhook-Timestamp": "1705329000"
        },
        "body": {
          "event_type": "loan.status_changed",
          "event_id": "uuid",
          "timestamp": "2024-01-15T14:29:55Z",
          "data": {
            "loan_application_id": "uuid",
            "loan_number": "LN-2024-001234",
            "old_status": "processing",
            "new_status": "underwriting",
            "changed_at": "2024-01-15T14:29:55Z",
            "changed_by": {
              "id": "uuid",
              "name": "Jane Doe"
            }
          }
        },
        "timestamp": "2024-01-15T14:30:00Z"
      },
      "response": {
        "status_code": 200,
        "headers": {
          "Content-Type": "application/json"
        },
        "body": "{\"received\": true, \"processed\": true}",
        "time_ms": 234,
        "timestamp": "2024-01-15T14:30:00Z"
      },
      "created_at": "2024-01-15T14:29:55Z",
      "completed_at": "2024-01-15T14:30:00Z"
    }
  }
}
```

### 5.11 Retry Webhook Delivery

Manually retry a failed delivery.

**Endpoint:** `POST /webhooks/deliveries/{delivery_id}/retry`

**Response:** `202 Accepted`
```json
{
  "success": true,
  "data": {
    "delivery_id": "uuid",
    "new_delivery_id": "uuid-new",
    "status": "queued",
    "attempt_number": 4
  }
}
```

### 5.12 List Available Events

Get list of all events that can be subscribed to.

**Endpoint:** `GET /webhooks/events`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "events": [
      {
        "event_type": "loan.created",
        "category": "loan",
        "description": "Triggered when a new loan application is created",
        "payload_schema": {
          "type": "object",
          "properties": {
            "loan_application_id": {"type": "string"},
            "loan_number": {"type": "string"},
            "borrower": {
              "type": "object",
              "properties": {
                "id": {"type": "string"},
                "name": {"type": "string"}
              }
            },
            "created_at": {"type": "string", "format": "date-time"}
          }
        },
        "example_payload": {
          "loan_application_id": "uuid",
          "loan_number": "LN-2024-001234",
          "borrower": {
            "id": "uuid",
            "name": "John Smith"
          },
          "created_at": "2024-01-15T10:00:00Z"
        }
      },
      {
        "event_type": "loan.status_changed",
        "category": "loan",
        "description": "Triggered when loan status changes",
        "payload_schema": {...},
        "example_payload": {...}
      },
      {
        "event_type": "document.uploaded",
        "category": "document",
        "description": "Triggered when a document is uploaded",
        "payload_schema": {...},
        "example_payload": {...}
      }
    ],
    "categories": ["loan", "document", "task", "borrower", "condition", "disclosure"]
  }
}
```

---

## 6. Templates API

### 6.1 List Templates

Get list of notification templates.

**Endpoint:** `GET /notifications/templates`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| category | string | Filter by category |
| channel | string | Filter by supported channel |
| status | string | draft, active, deprecated |
| search | string | Search in name/description |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "uuid",
        "template_code": "LOAN_STATUS_CHANGE",
        "template_name": "Loan Status Change Notification",
        "description": "Sent when a loan application status changes",
        "category": "loan_status",
        "channels": ["email", "sms", "push", "in_app"],
        "status": "active",
        "version": 3,
        "variables_count": 8,
        "created_at": "2024-01-01T10:00:00Z",
        "updated_at": "2024-01-10T14:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 45
    }
  }
}
```

### 6.2 Get Template

Retrieve a specific template.

**Endpoint:** `GET /notifications/templates/{template_id}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "LOAN_STATUS_CHANGE",
      "template_name": "Loan Status Change Notification",
      "description": "Sent when a loan application status changes",
      "category": "loan_status",
      "channels": ["email", "sms", "push", "in_app"],
      "content": {
        "email": {
          "subject": "Update on Your Loan Application {{loan_number}}",
          "body_html": "<html>...",
          "body_text": "Dear {{borrower_name}},\n\nYour loan application...",
          "from_name": "{{company_name}}",
          "from_address": "notifications@example.com"
        },
        "sms": {
          "body": "{{company_name}}: Your loan {{loan_number}} has moved to {{new_status}}. Questions? Call {{support_phone}}"
        },
        "push": {
          "title": "Loan Update",
          "body": "Your loan has moved to {{new_status}}",
          "data": {
            "loan_id": "{{loan_application_id}}",
            "action": "view_loan"
          }
        },
        "in_app": {
          "title": "Loan Status Updated",
          "body": "Your loan application {{loan_number}} has moved from {{old_status}} to {{new_status}}",
          "action_url": "/loans/{{loan_application_id}}",
          "action_label": "View Details"
        }
      },
      "variables": [
        {
          "name": "borrower_name",
          "type": "string",
          "required": true,
          "description": "Full name of the borrower"
        },
        {
          "name": "loan_number",
          "type": "string",
          "required": true,
          "description": "Loan application number"
        },
        {
          "name": "old_status",
          "type": "string",
          "required": true,
          "description": "Previous loan status"
        },
        {
          "name": "new_status",
          "type": "string",
          "required": true,
          "description": "New loan status"
        }
      ],
      "scheduling": {
        "default_priority": "normal",
        "respect_quiet_hours": true,
        "can_be_batched": false
      },
      "compliance": {
        "requires_consent": false,
        "regulatory_category": "transactional",
        "retention_days": 2555
      },
      "status": "active",
      "version": 3,
      "created_at": "2024-01-01T10:00:00Z",
      "created_by": {
        "id": "uuid",
        "name": "Admin User"
      },
      "updated_at": "2024-01-10T14:00:00Z"
    }
  }
}
```

### 6.3 Create Template

Create a new notification template.

**Endpoint:** `POST /notifications/templates`

**Request Body:**
```json
{
  "template_code": "DOCUMENT_REQUEST",
  "template_name": "Document Request Notification",
  "description": "Sent when documents are requested from the borrower",
  "category": "document_request",
  "channels": ["email", "sms", "push", "in_app"],
  "content": {
    "email": {
      "subject": "Action Required: Documents Needed for Loan {{loan_number}}",
      "body_html": "<html>...</html>",
      "body_text": "Dear {{borrower_name}},\n\nWe need the following documents..."
    },
    "sms": {
      "body": "{{company_name}}: Documents needed for loan {{loan_number}}. Check email or app for details."
    },
    "push": {
      "title": "Documents Needed",
      "body": "Please upload {{document_count}} document(s) for your loan"
    },
    "in_app": {
      "title": "Documents Requested",
      "body": "We need {{document_count}} document(s) to continue processing your loan",
      "action_url": "/loans/{{loan_application_id}}/documents",
      "action_label": "Upload Documents"
    }
  },
  "variables": [
    {
      "name": "borrower_name",
      "type": "string",
      "required": true
    },
    {
      "name": "document_count",
      "type": "integer",
      "required": true
    },
    {
      "name": "document_list",
      "type": "array",
      "required": true
    }
  ],
  "scheduling": {
    "default_priority": "high",
    "respect_quiet_hours": false
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "DOCUMENT_REQUEST",
      "status": "draft",
      "version": 1,
      "created_at": "2024-01-15T10:00:00Z"
    }
  }
}
```

### 6.4 Update Template

Update an existing template (creates new version).

**Endpoint:** `PUT /notifications/templates/{template_id}`

**Request Body:**
```json
{
  "content": {
    "email": {
      "subject": "Action Required: Documents Needed for Your Loan",
      "body_html": "<html>...updated...</html>"
    }
  },
  "change_summary": "Updated email subject for clarity"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "DOCUMENT_REQUEST",
      "version": 2,
      "previous_version": 1,
      "updated_at": "2024-01-15T11:00:00Z"
    }
  }
}
```

### 6.5 Preview Template

Preview a rendered template with sample variables.

**Endpoint:** `POST /notifications/templates/{template_id}/preview`

**Request Body:**
```json
{
  "channel": "email",
  "variables": {
    "borrower_name": "John Smith",
    "loan_number": "LN-2024-001234",
    "document_count": 3,
    "document_list": ["W-2", "Pay Stubs", "Bank Statements"]
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "preview": {
      "channel": "email",
      "subject": "Action Required: Documents Needed for Loan LN-2024-001234",
      "body_html": "<html>...rendered...</html>",
      "body_text": "Dear John Smith,\n\nWe need the following documents...",
      "from_name": "ABC Mortgage",
      "from_address": "notifications@example.com"
    },
    "variables_used": {
      "borrower_name": "John Smith",
      "loan_number": "LN-2024-001234"
    },
    "missing_variables": []
  }
}
```

### 6.6 Activate Template

Activate a template for use.

**Endpoint:** `POST /notifications/templates/{template_id}/activate`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "template_id": "uuid",
    "status": "active",
    "activated_at": "2024-01-15T12:00:00Z"
  }
}
```

---

## Common Response Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 202 | Accepted (async processing) |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Invalid/missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found |
| 409 | Conflict - Duplicate/conflict |
| 422 | Unprocessable Entity - Validation failed |
| 429 | Too Many Requests - Rate limited |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

---

## Rate Limiting

All API endpoints are rate limited:

| Endpoint Category | Rate Limit |
|-------------------|------------|
| Notification send | 100/minute |
| Bulk notification | 10/minute |
| Message send | 60/minute |
| Task operations | 120/minute |
| Webhook management | 30/minute |
| Template operations | 30/minute |

Rate limit headers returned:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705330800
```

---

## Webhook Payload Format

All webhooks follow a standard payload format:

```json
{
  "event_type": "loan.status_changed",
  "event_id": "uuid",
  "event_version": "1.0",
  "timestamp": "2024-01-15T14:30:00Z",
  "data": {
    // Event-specific payload
  },
  "metadata": {
    "correlation_id": "uuid",
    "source": "los-api"
  }
}
```

### Webhook Signature Verification

For HMAC-SHA256 signed webhooks:

```python
import hmac
import hashlib

def verify_signature(payload, signature, secret):
    expected = hmac.new(
        secret.encode('utf-8'),
        payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

Signature header format: `X-Webhook-Signature: sha256=<hex-encoded-signature>`
