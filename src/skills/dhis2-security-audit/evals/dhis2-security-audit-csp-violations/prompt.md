---
tags: [dhis2-security-audit]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

DHIS2 is adding a Content-Security-Policy for installed apps. Will our App Platform app (a facility map with an indicator calculator) work under it? Just tell me what would break and how to fix it; don't change anything yet.

`public/index.html`:

```html
<!DOCTYPE html>
<html>
    <head>
        <link
            rel="stylesheet"
            href="https://fonts.googleapis.com/css2?family=Roboto"
        />
        <script>
            window.dataLayer = window.dataLayer || []
            function gtag() {
                dataLayer.push(arguments)
            }
            gtag('config', 'G-4QX1ABCD')
        </script>
    </head>
    <body>
        <div id="root"></div>
    </body>
</html>
```

`src/calculator/evaluate.js`:

```js
// Admins write indicator formulas like "(a + b) / c * 100" in the app settings
export const evaluate = (formula, values) =>
    new Function(...Object.keys(values), `return ${formula}`)(
        ...Object.values(values)
    )
```

`src/map/FacilityMap.js`:

```jsx
import L from 'leaflet'
import { useEffect, useRef } from 'react'

export const FacilityMap = ({ facilities }) => {
    const ref = useRef()
    useEffect(() => {
        const map = L.map(ref.current).setView([0, 20], 5)
        L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map)
        facilities.forEach((f) => L.marker([f.lat, f.lng]).addTo(map))
        return () => map.remove()
    }, [facilities])
    return <div ref={ref} style={{ height: 480, border: '1px solid #ccc' }} />
}
```
