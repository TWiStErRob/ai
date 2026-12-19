---
name: notion
description: Work with Notion pages, databases, and properties through the Notion connector.
---

# Notion

Use the Notion plugin (MCP)'s available tools as they're documented.
This skill contains a few extra tricks on top of those.

## `Files & media` properties

When attaching files to a page in properties, avoid only referencing the external files and media directly.
**Download the file locally onto disk, then upload it to Notion servers, and then use the `file_upload` object to reference it.**
This prevents attachments from breaking over time as their origins expire.

In case the source of a file is known, add a reference to the original external website too.
(for example for an authenticated online-only ticket, or to mark the origin of a ticket/map/guidebook/etc.),
"attach" the external URL in addition to the uploaded file.

### External URLs in `Files & media` properties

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
