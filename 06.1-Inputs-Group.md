
## Input Group Wrapper (`<x-bs::input-group>`) 🧩

Die `input-group`-Komponente dient als Wrapper für komplexe Eingabefelder, die Addons (Texte, Icons) oder mehrere verbundene Inputs enthalten. Sie vereinfacht das Setzen eines **gemeinsamen Labels** und die Handhabung von **Größe** und **Fehler-Feedback** für die gesamte Gruppe.

### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `label` | String | `null` | Das optionale Label, das **über** der gesamten Input-Gruppe angezeigt wird. |
| `size` | String | `null` | Steuert die Größe der gesamten Gruppe und aller enthaltenen Inputs/Addons (`sm`, `lg`). |
| `name` | String | `null` | Optionaler Name, der für das **Fehler-Feedback** der gesamten Gruppe verwendet werden kann (setzt `.has-validation`). |

### **Sub-Komponente: `<x-bs::input-group.text>`**

Diese einfache Komponente erzeugt das standardmäßige Addon-Element **`<span class="input-group-text">`** innerhalb der Gruppe.

### **Verwendung**

Die Inputs innerhalb der Gruppe müssen den **`simple`**-Modus verwenden, damit sie keinen eigenen Wrapper, Label oder Fehler-Container rendern.

#### **Text-Addon (mit Label)**

```html
<x-bs::input-group label="Preis festlegen" size="lg">
    <x-bs::input-group.text>€</x-bs::input-group.text>
    <x-bs::input 
        name="amount" 
        placeholder="Betrag" 
        simple 
        wire:model="amount" 
        type="number"
    />
    <x-bs::input-group.text>.00</x-bs::input-group.text>
</x-bs::input-group>
```

#### **Mehrere Inputs in einer Gruppe**

```html
<x-bs::input-group label="E-Mail Adresse">
    <x-bs::input 
        name="suffix" 
        placeholder="name" 
        simple 
        wire:model="suffix" 
    />
    <x-bs::input-group.text>@</x-bs::input-group.text>
    <x-bs::input 
        name="domain" 
        placeholder="domain.com" 
        simple 
        wire:model="domain" 
    />
</x-bs::input-group>
```

#### **Mit Icons**

Die `input-group.text`-Komponente kann auch deine **`<x-bs::icon>`**-Komponente enthalten.

```html
<x-bs::input-group>
    <x-bs::input-group.text>
        <x-bs::icon name="search" />
    </x-bs::input-group.text>
    <x-bs::input 
        name="query" 
        placeholder="Suchen..." 
        simple 
        wire:model.live="query" 
    />
</x-bs::input-group>
```