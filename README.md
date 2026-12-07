# Course Resource Import

Moodle 5.3 alpha. Copyright 2026 Vaibhav. GPL v3 or later.

Turn a spreadsheet into resources in an **existing** course: upload a UTF-8 comma-separated CSV, preview it, then create hidden Pages and URL resources. No external services or libraries. This plugin does not create courses or sections, fetch links, or modify existing activities.

Install the `courseresourceimport` folder in Moodle's local plugins directory through normal Moodle installation steps. An editing teacher or manager with course activity-management and applicable module-add capabilities can open **Course Resource Import** from course navigation. Use a synthetic test course first.

## CSV

`section,type,title,content` (columns in this order). Section numbers are the numbers used by the course; section 0 means General. Use `page` for plain text or `url` for an absolute HTTP(S) link. Use the downloadable example as a starting point. Rows are validated together; repeated resource type/title within the same section are rejected. Limits: 30 resources, 128 KiB, 255 characters per title, 16,000 bytes per content cell. Pages are plain text only. URLs with embedded credentials are rejected.

The preview is held in the current Moodle session for up to 15 minutes; it does not create or modify course content. A second preview replaces the first. The plugin maintains no separate table or durable files. Standard Moodle resources and activity events are recorded normally. Uninstalling the importer does not remove resources it created.

## Alpha validation

Verified on clean Moodle 5.3.2 with PostgreSQL 17: installed via Moodle CLI; editing teacher and manager capability defaults; learner and non-editing teacher cannot import; permissions are course-specific; BOM and quoted multiline CSV; missing section, invalid URL and duplicate rejection. Tested the Moodle upload form, read-only preview and confirmation end to end with fictional content. Both resource types were correctly placed and hidden from the learner. No other Moodle versions or databases were tested.
