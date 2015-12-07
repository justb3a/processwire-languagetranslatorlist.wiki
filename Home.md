## Upgrade Error

wrong process assigned.

Fix:

```mysql
UPDATE field_process fp
LEFT JOIN pages p ON (p.id = fp.pages_id)
LEFT JOIN modules m ON (m.class="ProcessLanguageTranslator")
SET fp.data = m.id
WHERE p.name="language-translator";
```