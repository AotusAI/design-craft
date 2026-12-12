---
name: Craft CMS (Twig) design rules
description: Craft CMS (Twig) design edit rules. Use when editing Craft CMS source from Design Mode or for design changes in that stack.
trigger: manual
---
# Craft CMS (Twig): Design Mode edit rules

Craft CMS. Templates live in templates/ (partials in templates/_partials, components in templates/_components, included with {% include %}).
Change classes in the Twig markup; keep {{ }}, {% %} tags, entry fields and eager-loading queries intact.
Text that comes from entry fields is content: edit it in the Craft control panel, never hard-code it into the template.
