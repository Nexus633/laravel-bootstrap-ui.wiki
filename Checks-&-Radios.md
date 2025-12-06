## Check-Komponenten (Checkbox, Radio, Switch) 🎯

Diese Komponenten nutzen die **`check.base`** als Fundament, um standardisierte, Bootstrap-konforme Eingabefelder für `checkbox`, `radio` und `switch` zu erstellen. Sie vereinfachen die Livewire-Bindung und die Anzeige von Validierungsfehlern. Alle Komponenten verwenden das Namenspräfix `<x-bs::check.`.

### **Basis-Eigenschaften (`@props` von `check.base`)**

Alle Check-Komponenten erben die folgenden Eigenschaften:

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | String | *erforderlich* | Der HTML `name`-Attributwert. Wichtig für Livewire-Bindung und Validierung. |
| `label` | String | `null` | Der anzuzeigende Label-Text neben der Box/dem Switch. |
| `value` | Gemischt | `1` | Der Wert, der gesendet wird, wenn das Feld ausgewählt ist. |
| `checked` | Bool | `false` | Setzt das Feld standardmäßig auf `checked` (wird ignoriert, wenn `wire:model` verwendet wird). |
| `inline` | Bool | `false` | Zeigt die Checkbox/Radio-Gruppe nebeneinander an (`form-check-inline`). |
| `hint` | String | `null` | Ein Hinweistext, der unterhalb des Feldes angezeigt wird, wenn kein Validierungsfehler vorliegt. |
| `isSwitch` | Bool | `false` | **Intern:** Wird von `check.switch` auf `true` gesetzt, um das Switch-Styling (`form-switch`) zu aktivieren. |

-----

### **Checkbox (`<x-bs::check>`)**

Die Hauptkomponente für einfache Checkbox-Felder. Sie wird meist verwendet, um boolesche Zustände zu speichern (z.B. AGB akzeptiert).

#### **Verwendung**

```html
<x-bs::check
    name="terms_accepted"
    label="Ich akzeptiere die AGB"
    wire:model.live="accepted"
    hint="Dies ist eine Pflichtangabe."
/>
```

#### **Inline-Anordnung (für Gruppen)**

Wenn du mehrere Checkboxen in einer Zeile anordnen möchtest, verwende den `inline`-Prop:

```html
<div>
    <x-bs::check name="options" value="a" label="Option A" wire:model.live="opts" inline />
    <x-bs::check name="options" value="b" label="Option B" wire:model.live="opts" inline />
</div>
```

-----

### **Radio-Button (`<x-bs::check.radio>`)**

Wird verwendet, wenn der Benutzer nur **eine Option** aus einer Gruppe auswählen darf.

**Wichtig:** Alle Radio-Buttons in einer Gruppe müssen denselben **`name`**-Prop teilen, aber unterschiedliche **`value`**-Props haben.

#### **Verwendung**

```html
<div class="mb-4">
    <label class="fw-bold mb-2">Bevorzugte Farbe:</label>
    
    <x-bs::check.radio
        name="color"
        value="red"
        label="Rot"
        wire:model="selectedColor"
    />
    
    <x-bs::check.radio
        name="color"
        value="blue"
        label="Blau"
        wire:model="selectedColor"
    />
</div>
```

-----

### **Switch (`<x-bs::check.switch>`)**

Diese Komponente nutzt die **`form-switch`**-Klasse von Bootstrap, um eine Checkbox im Toggle-Stil darzustellen.

#### **Verwendung**

```html
<x-bs::check.switch
    name="notifications"
    label="E-Mail-Benachrichtigungen aktivieren"
    wire:model.live="sendNotifications"
/>
```

-----

### **Automatisches Feedback und Livewire**

Alle drei Komponenten nutzen dieselbe Validierungslogik und zeigen automatisch Bootstrap's **`invalid-feedback`** an, wenn `$errors->has($name)` zutrifft. Sie sind darauf ausgelegt, direkt mit **`wire:model`** in Livewire-Komponenten zu funktionieren.