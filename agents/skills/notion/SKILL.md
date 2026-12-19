---
name: notion
description: Work with Notion pages, databases, and properties through the Notion connector.
---

# Notion

Use the Notion plugin (MCP)'s available tools as they're documented.
This skill contains a few extra tricks on top of those.

## URLs in `Files & media` properties

Use `notion-update-page` with `command: "update_properties"`.
In the Files & media array, pass an external link as a plain HTTPS URL string.
Mix URL strings with completed `file_upload` objects when the property needs both links and uploaded files.

```json
{
  "page_id": "<page-id>",
  "command": "update_properties",
  "properties": {
    "Attachments": [
      "https://example.com/guide",
      { "type": "file_upload", "file_upload": { "id": "<upload-id>" } }
    ]
  }
}
```

Fetch the page first and use the exact property name.
The write replaces the entire array.
Preserve existing entries you want to keep, copying hosted-file references such as `notion-file-block://…` exactly as returned by `notion-fetch`.
Fetch the page again to verify the saved list.
