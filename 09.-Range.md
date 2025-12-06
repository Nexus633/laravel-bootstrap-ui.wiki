## Range-Slider (`<x-bs::range>`) 🎚️

Die `range`-Komponente dient zur Erstellung eines gestylten **HTML5 Range-Input-Sliders** (`type="range"`), der das **Bootstrap-Klassenset** (`form-range`) verwendet. Sie vereinfacht die Konfiguration der Wertebereiche und die Integration von Livewire-Bindungen und Validierungs-Feedback.

### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | String | *erforderlich* | Der HTML `name`-Attributwert. Wichtig für Livewire-Bindung und Validierung. |
| `label` | String | `null` | Das anzuzeigende Label oberhalb des Sliders. |
| `min` | Integer | `0` | Der minimale Wert. |
| `max` | Integer | `100` | Der maximale Wert. |
| `step` | Integer | `1` | Die Schrittweite, in der sich der Wert ändern lässt. |
| `hint` | String | `null` | Ein Hinweistext, der unterhalb des Sliders angezeigt wird. |

### **Basis-Verwendung**

```html
<x-bs::range
    name="volume"
    label="Lautstärke (0-10)"
    min="0"
    max="10"
    step="0.5"
    hint="Ziehe, um die Lautstärke einzustellen."
    wire:model="currentVolume"
/>
```

-----

## Steuerung und Wertanzeige (Performance-Optimiert)

Da das native Range-Input **keine automatische Wertanzeige** hat und Livewire-Updates während des Ziehens (Dragging) die Performance beeinträchtigen können, gibt es zwei Methoden zur Handhabung.

### **Methode A: Livewire mit Debounce (Nur bei geringer Serverlast)**

Diese Methode verzögert das Senden des Wertes an den Server, bis der Benutzer für eine bestimmte Zeit **pausiert** hat. Die Wertanzeige (Label) wird jedoch **verzögert** aktualisiert, da sie auf die Antwort des Servers warten muss.

```html
<x-bs::range
    name="volume"
    label="Lautstärke"
    min="0"
    max="100"
    
    {{-- WICHTIG: Senden des Wertes wird um 500ms verzögert --}}
    wire:model.live.debounce.500ms="volume"
/>

<p>Aktueller Wert: {{ $volume }}</p>
```

-----

### **Methode B: Alpine.js und Livewire (`@entangle`) - Empfohlen**

Dies ist die **empfohlene Methode** für eine flüssige Benutzererfahrung. Die Wertanzeige wird sofort über Alpine.js im Browser aktualisiert, während der Wert an Livewire gesendet wird, wenn der Benutzer den Slider **loslässt** (`wire:model` ohne `.live`).

#### **Warum Alpine.js im Vorteil ist**

Die Wertanzeige erfolgt rein **clientseitig** (im Browser), was zu einer **sofortigen, flüssigen Aktualisierung** führt. Es werden keine unnötigen Server-Requests während des Ziehens ausgelöst, was die Serverlast drastisch reduziert und die Benutzererfahrung verbessert.

#### **Beispiel (Optimale Lösung)**

```html
<div x-data="{ rangeValue: @entangle('brightness') }">

    <label for="range-brightness" class="form-label">
        Helligkeit: <span x-text="rangeValue"></span>%
    </label>

    <x-bs::range
        name="brightness"
        id="range-brightness"
        min="0"
        max="255"
        
        {{-- 1. ECHTE LIVEWIRE-BINDUNG (sendet beim Loslassen) --}}
        wire:model="brightness" 
        
        {{-- 2. SOFORTIGE FRONTEND-BINDUNG MIT ALPINE --}}
        x-model="rangeValue"
    />

</div>
```

**Erklärung der Variablen:**

  * **`@entangle('brightness')`**: Stellt sicher, dass die Alpine-Variable `rangeValue` den gleichen Wert hat wie die Livewire-Eigenschaft `$brightness`.
  * **`x-model="rangeValue"`**: Stellt die sofortige, flüssige Aktualisierung des Sliders und des `<span>` im Frontend sicher.
  * **`wire:model="brightness"`**: Sendet den Wert nur dann an den Server (an die Eigenschaft `$brightness`), wenn der Benutzer den Slider **loslässt** (standardmäßiges Livewire-Verhalten für Inputs).