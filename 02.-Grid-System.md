## Grid System: Container, Row & Col 📐

Diese Komponenten bieten eine vereinfachte Syntax, um das responsive **Bootstrap 5 Grid System** zu nutzen. Sie bündeln die wichtigsten Klassen (`container`, `row`, `col`) in leicht lesbaren Blade-Tags (`<x-bs::container>`, `<x-bs::row>`, `<x-bs::row.col>`).

### **Container (`<x-bs::container>`)**

Der Container ist das grundlegende Element, das den Inhalt zentriert und begrenzt.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `fluid` | Bool | `false` | Legt die Breite auf **100%** fest (`.container-fluid`). |
| `size` | String | `null` | Definiert eine feste Breakpoint-Breite (`sm`, `md`, `lg`, `xl`, `xxl`). |

#### **Verwendung**

```html
<x-bs::container fluid>
    Seiteninhalt in voller Breite.
</x-bs::container>

<x-bs::container size="lg">
    Zentrierter Inhalt mit maximaler Breite (z.B. 960px).
</x-bs::container>

<x-bs::container>
    Standard-zentrierter Inhalt.
</x-bs::container>
```

-----

### **Row (`<x-bs::row>`)**

Die Row-Komponente erzeugt einen **Grid-Reihe** (`.row`) und dient als Wrapper für Spalten (`row.col`). Sie ermöglicht die einfache Steuerung der Abstände (Gutter) zwischen den Spalten.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `g` | Integer (0-5) | `null` | Setzt den **allgemeinen Gutter-Abstand** (`.g-*`) für horizontalen und vertikalen Abstand. |
| `gx` | Integer (0-5) | `null` | Setzt den **horizontalen Gutter-Abstand** (`.gx-*`). Überschreibt `g` horizontal. |
| `gy` | Integer (0-5) | `null` | Setzt den **vertikalen Gutter-Abstand** (`.gy-*`). Überschreibt `g` vertikal. |

#### **Verwendung**

```html
<x-bs::container>
    <x-bs::row g="3">
        <x-bs::row.col size="6">Spalte 1</x-bs::row.col>
        <x-bs::row.col size="6">Spalte 2</x-bs::row.col>
    </x-bs::row>

    <x-bs::row gx="5" gy="2">
        <x-bs::row.col size="4">Spalte 3</x-bs::row.col>
        <x-bs::row.col size="4">Spalte 4</x-bs::row.col>
        <x-bs::row.col size="4">Spalte 5</x-bs::row.col>
    </x-bs::row>
</x-bs::container>
```

-----

### **Col (`<x-bs::row.col>`)**

Die Col-Komponente definiert eine **Spalte** innerhalb einer **Row** und steuert deren Breite und Verhalten über verschiedene Breakpoints hinweg. Das Bootstrap Grid arbeitet mit **12 Spalten**.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `size` | Integer (1-12) / `auto` | `null` | Standardgröße für alle Breakpoints oder feste Breite (`.col-*`). Wenn **keine** Größenangabe erfolgt, wird `.col` verwendet (automatische gleichmäßige Aufteilung). |
| `sm` / `md` / `lg` / `xl` / `xxl` | Integer (1-12) / `auto` | `null` | Responsive Größenanpassung für spezifische Breakpoints. Erzeugt z.B. `.col-lg-6`. |
| `order` | Integer (0-5) / `first` / `last` | `null` | Ändert die Reihenfolge der Spalten (`.order-*`). |

#### **Verwendung**

```html
<x-bs::row>
    <x-bs::row.col size="6">Hälfte</x-bs::row.col>
    <x-bs::row.col size="6">Hälfte</x-bs::row.col>
</x-bs::row>

<x-bs::row class="mt-4">
    <x-bs::row.col md="4" lg="3">
        Sidebar
    </x-bs::row.col>

    <x-bs::row.col md="8" lg="9">
        Hauptinhalt
    </x-bs::row.col>
</x-bs::row>

<x-bs::row class="mt-4">
    <x-bs::row.col lg="6" order="last">
        Wird auf großen Bildschirmen zuletzt angezeigt.
    </x-bs::row.col>
    <x-bs::row.col lg="6" order="first">
        Wird auf großen Bildschirmen zuerst angezeigt.
    </x-bs::row.col>
</x-bs::row>
```