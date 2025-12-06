## Passwort-Eingabefeld (`<x-bs::password>`) 🔒

Die `password`-Komponente erzeugt ein Passwort-Eingabefeld, das standardmäßig über einen **Toggle-Button** verfügt, um die Sichtbarkeit des eingegebenen Textes umzuschalten. Die Logik nutzt **Alpine.js** für den sofortigen Wechsel des Input-Typs (`password` $\leftrightarrow$ `text`).

### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | String | *erforderlich* | Der HTML `name`-Attributwert (für Bindung und Validierung). |
| `label` | String | `null` | Das anzuzeigende Label. |
| `placeholder` | String | `null` | Der Platzhalter-Text im Feld. |
| `hint` | String | `null` | Ein Hinweistext unterhalb des Feldes. |
| `toggle` | Bool | `true` | Steuert, ob der **Sichtbarkeits-Toggle-Button** (das Auge) angezeigt werden soll. |
| `icon` | String | `null` | Fügt ein statisches Icon links in der Input-Group hinzu (z.B. `bi bi-key`). |
| `toggleShowIcon` | String | `eye-slash` | Das Icon, das angezeigt wird, wenn das Passwort **sichtbar** ist (z.B. das durchgestrichene Auge). Kann über `toggle:show` Attribut überschrieben werden. |
| `toggleHideIcon` | String | `eye` | Das Icon, das angezeigt wird, wenn das Passwort **verborgen** ist (z.B. das offene Auge). Kann über `toggle:hide` Attribut überschrieben werden. |

### **Basis-Verwendung**

```html
<x-bs::password
    name="password"
    label="Passwort festlegen"
    placeholder="Mindestens 8 Zeichen"
    hint="Wir speichern Passwörter verschlüsselt."
    wire:model="newPassword"
/>
```

### **Erweiterte Konfiguration**

#### **1. Mit statischem Icon (links)**

Wenn du zusätzlich zum Toggle-Button ein Icon am Anfang des Feldes anzeigen möchtest (z.B. ein Schloss- oder Schlüssel-Icon):

```html
<x-bs::password
    name="password"
    icon="key"
    placeholder="Passwort"
/>
```

#### **Toggle-Button deaktivieren**

Wenn du nur ein reguläres, statisches Passwort-Feld möchtest, kannst du den Toggle deaktivieren:

```html
<x-bs::password
    name="secret"
    label="API-Schlüssel"
    :toggle="false"
/>
```

#### **Custom Icons**

Du kannst die Icons für den Toggle-Button anpassen, indem du die Properties `toggle:show` und `toggle:hide` verwendest.

```html
<x-bs::password
    name="password"
    label="Geheimcode"
    toggle:show="lock"        {{-- Zeigt das Schloss, wenn sichtbar --}}
    toggle:hide="unlock"      {{-- Zeigt das offene Schloss, wenn verborgen --}}
/>
```

### **Funktionsweise des Toggles**

Die Komponente nutzt die Alpine.js-Variable `show` (`x-data="{ show: false }"`).

1.  **Input-Typ:** Der Input-Tag verwendet `:type="show ? 'text' : 'password'"`. Wenn `show` `true` ist, wird das Feld temporär zu `text`.
2.  **Button-Klick:** Der Button verwendet `@click="show = !show"`, um den Status umzuschalten.
3.  **Icon-Wechsel:** Das Icon im Button wechselt dynamisch über `:class="show ? 'eye-slash' : 'eye'"`, um den aktuellen Zustand widerzuspiegeln.
