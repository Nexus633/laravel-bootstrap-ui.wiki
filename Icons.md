## Icon-Komponente (`<x-bs::icon>`) 💡

Die `icon`-Komponente dient zur standardisierten und einfachen Verwendung von **Bootstrap Icons** (via `i`-Tag) in deinen Komponenten und Views. Sie bietet Optionen zur Größen- und Farbsteuerung (Variante).

### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | String | *erforderlich* | Der Name des **Bootstrap Icons** (z.B. `gear`, `check`, `bi-person`). Das Präfix `bi-` wird automatisch hinzugefügt, falls es fehlt. |
| `size` | Integer (1-6) | `null` | Definiert die Größe mittels Bootstrap **`fs-*`** Utility-Klassen. `1` ist am größten, `6` am kleinsten. |
| `variant` | String | `null` | Definiert die Textfarbe mittels Bootstrap **`text-*`** Utility-Klassen (`primary`, `success`, `danger` etc.). |
| `asInput` | Bool | `false` | Gibt das Icon in einem `<span>` mit der Klasse **`input-group-text`** aus. Nützlich zur Verwendung in Input-Gruppen. |

-----

### **Basis-Verwendung**

Du kannst das Icon einfach über seinen Namen einfügen und seine Größe sowie Farbe steuern:

```html
<p>
    {{-- Zeigt ein grünes Icon in der Größe fs-4 an --}}
    <x-bs::icon name="check-circle" variant="success" size="4" />
    Erfolgreich gespeichert.
</p>
```

-----

### **Verwendung in Input-Gruppen**

Um das Icon als Teil eines **`input-group-text` Add-ons** zu verwenden, nutze die Eigenschaft `asInput` (oder die Kurzform `as:input`). Dies ist ideal zur Kombination mit deiner `input-group`-Komponente.

**Beispiel:**

```html
<x-bs::input-group label="Benutzername">
    {{-- Das Icon wird in einen input-group-text-Span verpackt --}}
    <x-bs::icon name="person" as-input /> 
    <input type="text" class="form-control" placeholder="Benutzername">
</x-bs::input-group>
```