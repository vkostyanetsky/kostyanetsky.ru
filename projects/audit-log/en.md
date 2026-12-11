---
title: Data History
description: A data versioning system for FirstBit ERP built on the platform’s native
  capabilities.
created: 2022-07-16 00:00:00
stacks:
- 1c-v8
- fb-erp
options:
- no-rss
- draft
---

In the FirstBit ERP configuration, I replaced the data versioning subsystem from the Standard Subsystems Library with the platform’s built-in [mechanism](https://wonderland.v8.1c.ru/blog/istoriya-dannykh/) for the same purpose. The project included:

1. An algorithm for migrating change history from information registers to the platform’s built-in storage.
2. A data processor for enabling and disabling history for objects and their attributes. An early version is [available](https://github.com/vkostyanetsky/AuditLogSettings) on GitHub.
3. A data processor that displays changes to different objects over a specified period in a single list.
4. An analysis of configuration objects to disable data history for objects that do not need versioning, such as unpartitioned 1cFresh objects and internal catalogs.
5. Changes to the algorithms for exporting an infobase to XML files and importing it back, so that data history is also exported and restored.
