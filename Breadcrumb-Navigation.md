## Breadcrumb Navigation (`<x-bs::breadcrumb>`) 🧭

Das Breadcrumb-System dient dazu, die aktuelle Position des Benutzers innerhalb der Website-Hierarchie anzuzeigen. Es besteht aus dem Hauptcontainer (`breadcrumb`) und den einzelnen Links/Elementen (`breadcrumb.item`).

### **Breadcrumb Hauptkomponente (`<x-bs::breadcrumb>`)**

Die Hauptkomponente definiert den Wrapper (`<nav>`) und die Liste (`<ol>`) und ermöglicht die Anpassung des Trennzeichens.

#### **Verfügbare Eigenschaft (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `divider` | String | `null` | Definiert ein **benutzerdefiniertes Trennzeichen** zwischen den Elementen (z.B. `>`, `|`). Nutzt die CSS-Variable `--bs-breadcrumb-divider`. |

#### **Verwendung**

```html
<x-bs::breadcrumb divider=">">
    <x-bs::breadcrumb.item href="/" title="Startseite" />
    <x-bs::breadcrumb.item href="/profile" title="Mein Profil" />
    <x-bs::breadcrumb.item title="Einstellungen" /> {{-- Aktive Seite --}}
</x-bs::breadcrumb>
```

-----

### **Breadcrumb Item (`<x-bs::breadcrumb.item>`)**

Die Item-Komponente erzeugt die einzelnen Listenpunkte (`<li>`) und unterscheidet automatisch zwischen einem Link und dem aktuell aktiven Element.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `href` | String | `null` | Die URL für den Link. Wenn dieser Prop fehlt, wird das Item automatisch als **aktiv** betrachtet. |
| `active` | Bool | `false` | Erzwingt den aktiven Status, auch wenn `href` gesetzt ist (meist unnötig). |
| `icon` | String | `null` | Fügt ein Bootstrap Icon vor dem Text hinzu. |
| `title` | String | `null` | Der anzuzeigende Text. Alternativ kann der Text über den Slot übergeben werden. |

#### **Status-Logik**

  * **Aktiv (kein Link):** Wenn `href` fehlt, erhält das Element die Klasse `.active` und das Attribut `aria-current="page"`.
  * **Link:** Wenn `href` vorhanden ist, wird der Inhalt in ein `<a>`-Tag verpackt.

#### **Verwendung**

```html
<x-bs::breadcrumb>
    <x-bs::breadcrumb.item href="/dashboard" icon="bi-house" title="Dashboard" />
    
    {{-- Aktive Seite (ohne href) --}}
    <x-bs::breadcrumb.item title="Berichte" class="fw-bold" />
    
    {{-- Link mit Text im Slot --}}
    <x-bs::breadcrumb.item href="/users">
        Benutzerverwaltung
    </x-bs::breadcrumb.item>
</x-bs::breadcrumb>
```