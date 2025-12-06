## Button-Komponente (`<x-bs::button>`) 🖱️

Die Button-Komponente dient zur Erstellung von **Bootstrap-Buttons** und **Button-Links**. Sie bietet eine vereinfachte Syntax für Varianten, Größen, Icons, Livewire-Ladezustände und unterstützt die korrekte Positionierung von Badges.

### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `variant` | String | `primary` | Die Farbe/Stil des Buttons (z.B. `success`, `danger`, `dark`). |
| `outline` | Bool | `false` | Setzt den Button-Stil auf **Outline** (`btn-outline-*`). |
| `size` | String | `null` | Die Größe des Buttons (`sm`, `lg`). |
| `type` | String | `button` | Der HTML-Button-Typ (`submit`, `reset`, `button`). Ignoriert, wenn `href` gesetzt ist. |
| `icon` | String | `null` | *Platzhalter, falls in `button-content` verwendet.* |
| `loading` | String | `null` | Fügt **`wire:loading.attr="disabled"`** hinzu und zielt auf die angegebene Livewire-Methode oder Eigenschaft. |
| `dismiss` | String | `alert` | Speziell für den Stil `variant="close"`: Definiert, was geschlossen werden soll (z.B. `modal`, `offcanvas`). |
| `relative` | Bool | `false` | Setzt die Klasse **`position-relative`**. **Erforderlich** für die korrekte Platzierung von **Badges** (siehe Abschnitt 8.2). |

-----

### **Basis-Verwendung**

Die Komponente passt ihren HTML-Tag automatisch an: Hat der Button ein **`href`**-Attribut, wird er zu einem **Link (`<a>`)**; andernfalls bleibt er ein **Button (`<button>`)**.

```html
<x-bs::button variant="success" size="lg" type="submit">
    Daten speichern
</x-bs::button>

<x-bs::button variant="danger" outline href="/delete-all">
    Alles löschen
</x-bs::button>
```

-----

### **Livewire und Ladezustand**

Die Eigenschaft **`loading`** kann verwendet werden, um den Button automatisch zu deaktivieren, solange die entsprechende Livewire-Aktion ausgeführt wird.

```html
<x-bs::button 
    variant="primary" 
    wire:click="save" 
    loading="save"
>
    Speichern (Deaktiviert sich beim Klick)
</x-bs::button>
```

-----

### **Verwendung mit Badges (`relative` Prop)**

Wenn du ein **Badge** in oder auf dem Button positionieren möchtest (z.B. für Benachrichtigungszähler), musst du den Prop **`relative`** setzen. Dies ermöglicht dem Badge, sich absolut innerhalb des Buttons zu positionieren.

```html
<x-bs::button variant="warning" relative>
    {{-- Der Button erhält die Klasse position-relative --}}
    Posteingang

    <x-bs::badge type="danger" position="top-end" pill>
        99+
    </x-bs::badge>
</x-bs::button>
```