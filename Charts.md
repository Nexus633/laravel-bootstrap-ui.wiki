# Charts (Data Visualization)

Die Chart-Komponenten bieten einen vollständigen, reaktiven Wrapper um **Chart.js**, der speziell für die Nutzung in **Livewire 3** und **Bootstrap 5** optimiert wurde.

Diese Komponenten lösen automatisch komplexe Probleme der Integration, wie z.B. Canvas-Re-Rendering, Memory-Leaks und Konflikte mit dem AlpineJS Reactivity-System. Du kannst professionelle Diagramme erstellen, indem du einfach PHP-Arrays an die Blade-Komponenten übergibst.

## Verfügbare Komponenten

  * `x-bs::chart.bar` – Balkendiagramm
  * `x-bs::chart.line` – Liniendiagramm
  * `x-bs::chart.doughnut` – Ringdiagramm
  * `x-bs::chart.pie` – Tortendiagramm

-----

## 🚀 Basic Usage

Ein einfaches Beispiel für ein Balkendiagramm innerhalb einer Livewire-View.

```html
<x-bs::chart.bar
    :labels="['Jan', 'Feb', 'Mär']"
    :datasets="[
        [
            'label' => 'Verkäufe',
            'data' => [12, 19, 3],
            'backgroundColor' => 'bs:primary', 
            'borderRadius' => 4
        ]
    ]"
/>
```

-----

## 🎨 Bootstrap Color Integration

Ein Kern-Feature dieser Bibliothek ist die **Bootstrap-Farb-Integration**. Anstatt Hex-Codes (z.B. `#0d6efd`) hardzucoden, kannst du unsere spezielle `bs:` Syntax nutzen.

Die Komponente löst diese Strings zur Laufzeit via JavaScript in die **echten CSS-Variablen** deines aktuellen Bootstrap-Themes auf. Das bedeutet: Wenn du dein Theme änderst (z.B. Dark Mode), passen sich die Charts automatisch an.

| Syntax | Beschreibung | Beispiel |
| :--- | :--- | :--- |
| `bs:primary` | Die primäre Theme-Farbe. | `#0d6efd` |
| `bs:danger` | Rot (Fehler/Gefahr). | `#dc3545` |
| `bs:success` | Grün (Erfolg). | `#198754` |
| `bs:warning` | Gelb (Warnung). | `#ffc107` |
| `bs:info` | Cyan (Info). | `#0dcaf0` |
| `bs:primary:0.5` | Primärfarbe mit **50% Transparenz**. | `rgba(13, 110, 253, 0.5)` |

**Beispiel Implementierung in PHP:**

```php
'datasets' => [
    [
        'label' => 'Dataset A',
        'backgroundColor' => ['bs:primary', 'bs:warning', 'bs:danger'], // Automatisch aufgelöst
        'borderColor' => 'bs:dark'
    ]
]
```

-----

## ⚡ Livewire Reactivity & Best Practices

Charts in einer SPA-ähnlichen Umgebung wie Livewire sind technisch anspruchsvoll. Beachte folgende zwei Regeln, um Flackern oder Fehler bei Updates zu vermeiden:

### 1\. Der `wire:key` (Essentiell)

Wenn sich die Datenbasis des Charts ändert, muss Livewire wissen, dass es das Element neu zeichnen soll. Da Chart.js ein Canvas-Element "besetzt", kann Livewire es nicht einfach patchen.

**Lösung:** Umschließe den Chart mit einem Container, der einen dynamischen `wire:key` hat.

```html
<div wire:key="chart-{{ uniqid() }}">
    <x-bs::chart.line 
        :labels="['Mo', 'Di']" 
        :datasets="[
             ['label' => 'Test', 'data' => [(int)$valueA, (int)$valueB]]
        ]" 
    />
</div>
```

### 2\. Type Casting (Fehlervermeidung)

Livewire sendet leere Input-Felder oft als leeren String `""` oder `null`. Chart.js kann damit nicht rechnen und bricht das Rendering ab (was oft dazu führt, dass Tooltips nicht mehr gehen).

**Lösung:** Caste deine Variablen im Blade-Template explizit zu `int` oder `float`.

```php
'data' => [
    (int) $this->umsatz, 
    (int) ($this->gewinn ?? 0) // Fallback bei null
]
```

-----

## ⚙️ Attribute & Konfiguration

Alle Komponenten akzeptieren die Standard-Konfiguration von Chart.js V4.

| Attribut | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `labels` | `array` | `[]` | Die Beschriftungen der X-Achse (z.B. `['Mo', 'Di']`). |
| `datasets` | `array` | `[]` | Array von Datasets (Struktur siehe Chart.js Doku). |
| `options` | `array` | `[]` | Globale Chart-Optionen (Legende, Skalen, Tooltips). |
| `height` | `string` | `null` | Optional: Höhe des Canvas (z.B. `'300'`). Wenn leer, ist der Chart responsiv. |

### Typ-Spezifische Optionen

Du kannst diese Keys direkt im Dataset-Array verwenden:

  * **Line Chart (`x-bs::chart.line`):**

      * `tension`: Zahl zwischen `0` (eckig) und `1` (rund). Standardempfehlung: `0.4`.
      * `fill`: `true` / `false` (Füllt den Bereich unter der Linie).

  * **Doughnut / Pie (`x-bs::chart.doughnut`):**

      * `cutout`: Größe des Innenradius (z.B. `'70%'` oder `'50px'`).

-----

## 🐛 Troubleshooting

### "Canvas is already in use" Fehler?

Dies passiert, wenn Livewire das DOM aktualisiert, aber die alte Chart-Instanz von Chart.js noch im Speicher hängt.

  * **Unsere Lösung:** Die Komponenten rufen automatisch `destroy()` auf, bevor sie neu rendern.
  * **Dein To-Do:** Stelle sicher, dass du `wire:key` verwendest (siehe oben), wenn sich die Daten drastisch ändern.

### Hover / Tooltips funktionieren nicht?

Wenn der Chart angezeigt wird, aber nicht auf die Maus reagiert:

1.  **AlpineJS Konflikt:** Unsere Library nutzt eine spezielle "Closure-Technik", um die Chart-Instanz vor AlpineJS-Proxies zu verstecken. Stelle sicher, dass du die `ui-core.js` korrekt eingebunden hast (`<x-bs::scripts />`).
2.  **Layout Overlap:** Prüfe mit den DevTools, ob ein anderes Element (z.B. ein Input-Group Addon oder ein Container mit hohem Padding) unsichtbar **über** dem Canvas liegt (`z-index` Problem).