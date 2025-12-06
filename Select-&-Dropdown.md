### **Sub-Komponenten (Menü-Inhalt)**

Der Inhalt des Dropdown-Menüs wird mithilfe spezifischer Sub-Komponenten definiert, die alle in den **Slot** der Hauptkomponente gehören.

| Sub-Komponente | Beschreibung |
| :--- | :--- |
| `<x-bs::dropdown.item>` | Ein einzelner Menüpunkt. Kann ein `<a>` (mit `href`) oder ein `<button>` sein. |
| `<x-bs::dropdown.header>` | Erstellt eine nicht klickbare Überschrift innerhalb des Menüs. |
| `<x-bs::dropdown.divider>` | Eine horizontale Trennlinie (`<hr>`). |

#### **`dropdown.item` Eigenschaften**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `icon` | String | `null` | Eine Bootstrap Icon-Klasse oder ein **Name** für die **`<x-bs::icon>`** Komponente. |
| `href` | String | `null` | Die URL, falls es sich um einen Link handeln soll (`<a>`). Fehlt `href`, wird ein `<button>` verwendet. |
| `active` | Bool | `false` | Hebt das Item als aktuell ausgewählt hervor. |
| `disabled` | Bool | `false` | Deaktiviert das Item. |
| `danger` | Bool | `false` | Färbt den Text rot (z.B. für Löschaktionen). |

### **Icon-Nutzung in Dropdown-Items**

Du hast zwei Möglichkeiten, Icons in einem `dropdown.item` zu verwenden:

1.  **Inline über den `icon`-Prop:** Dies ist die **empfohlene Methode**, da die Komponente das Icon automatisch mit den notwendigen Klassen (`me-2 opacity-75`) versieht. Du übergibst entweder eine komplette **Bootstrap Icon-Klasse** (`bi-pencil`) oder, falls vorhanden, den **Kurznamen** für eine dedizierte **`<x-bs::icon>`-Komponente**.

      * **Beispiel (Inline-Prop):**
        ```html
        <x-bs::dropdown.item wire:click="editUser(1)" icon="bi-pencil">
            Bearbeiten
        </x-bs::dropdown.item>
        ```

2.  **Manuell über den Slot:** Du kannst das Icon direkt in den Slot des Items platzieren, was besonders nützlich ist, wenn du die **`<x-bs::icon>`-Komponente** verwenden möchtest, anstatt die Klasse im Prop zu übergeben.

      * **Beispiel (Manuell mit Komponente):**
        ```html
        <x-bs::dropdown.item href="/user/{{ $user->id }}">
            <x-bs::icon name="eye" /> Details ansehen
        </x-bs::dropdown.item>
        ```

### **Beispiel: Dropdown mit allen Elementen**

```html
<x-bs::dropdown icon="bi-three-dots-vertical" no-caret align="end">
    <x-bs::dropdown.header>Benutzer-Aktionen</x-bs::dropdown.header>

    {{-- Manuell mit <x-bs::icon> --}}
    <x-bs::dropdown.item href="/user/{{ $user->id }}">
        <x-bs::icon name="eye" /> Details ansehen
    </x-bs::dropdown.item>

    {{-- Inline über 'icon' Prop --}}
    <x-bs::dropdown.item wire:click="editUser({{ $user->id }})" icon="bi-pencil">
        Bearbeiten
    </x-bs::dropdown.item>

    <x-bs::dropdown.divider/>

    <x-bs::dropdown.item wire:click="deleteUser({{ $user->id }})" icon="bi-trash" danger>
        Löschen
    </x-bs::dropdown.item>
</x-bs::dropdown>
```