---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Please do an App Hub security review of this classic DHIS2 app submission. It has no package.json.

manifest.webapp:

```json
{
    "version": "1.2.0",
    "name": "Facility Notes",
    "launch_path": "index.html",
    "activities": { "dhis": { "href": "*" } }
}
```

index.html:

```html
<script src="lib/jquery-1.12.4.min.js"></script>
<script src="js/app.js"></script>
<div id="settings"></div>
<table id="notes"></table>
```

js/app.js:

```js
function loadSettings() {
    return fetch('../api/dataStore/facility-notes/settings', {
        credentials: 'include',
    }).then((r) => r.json())
}
function render(settings, notes) {
    document.getElementById('settings').innerHTML =
        `<input id="title" value="${settings.title}"><div style="background:${settings.color}">${settings.banner}</div>`
    $('#notes').html(
        notes
            .map((n) => `<tr><td>${n.author}</td><td>${n.text}</td></tr>`)
            .join('')
    )
}
function saveNote(text) {
    return fetch('../api/dataStore/facility-notes/note-' + Date.now(), {
        method: 'POST',
        credentials: 'include',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ author: window.currentUser, text }),
    })
}
```
