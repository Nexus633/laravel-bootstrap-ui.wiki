
## Theme Toggle: Dark/Light Mode Umschalter 🌓

Dieses System ermöglicht die Umschaltung des globalen Bootstrap-Themes (Dark/Light Mode) und bietet sowohl clientseitige als auch serverseitige Steuerungsmöglichkeiten.

### **Die ThemeSwitch Facade (Serverseitige Steuerung) ⚙️**

Die `ThemeSwitch` Facade erlaubt es, den Theme-Modus direkt aus **PHP-Code** (Controller, Services, etc.) zu setzen. Der gewählte Modus wird in der **Laravel Session** gespeichert und **überschreibt** lokale Benutzereinstellungen.

#### **Verfügbare Methoden**

| Methode | Beschreibung | Session-Aktion |
| :--- | :--- | :--- |
| `ThemeSwitch::darkMode()` | Erzwingt den **dunklen Modus**. | Session-Variable `bs-theme` auf `dark` setzen. |
| `ThemeSwitch::lightMode()` | Erzwingt den **hellen Modus**. | Session-Variable `bs-theme` auf `light` setzen. |
| `ThemeSwitch::autoMode()` | Löscht die Session-Einstellung und fällt auf die **lokale/System-Einstellung** zurück. | Session-Variable `bs-theme` entfernen. |
| `ThemeSwitch::current()` | Gibt den aktuellen Session-Wert (`dark`, `light` oder `auto`) zurück. | Liest Session-Variable `bs-theme`. |

**Beispiel:**

```php
use Nexus633\BootstrapUi\Facades\ThemeSwitch;

// Erzwingt den Dark Mode für alle nachfolgenden Requests in dieser Session
ThemeSwitch::darkMode();
```

-----

### **Die Theme Toggle Komponente (`<x-bs::theme-toggle>`)**

Diese Blade-Komponente erstellt den klickbaren Button, der die **clientseitige Umschalt-Logik** (via Alpine.js und `localStorage`) auslöst.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `variant` | String | `outline-secondary` | Die Bootstrap Button-Variante (Farbe/Stil). |
| `size` | String | `null` | Die Bootstrap Button-Größe (`sm`, `lg`). |
| `lightIcon` | String | `bi bi-sun-fill` | Die CSS-Klasse für das Icon im **Light Mode**. (Alternativ über `icon:light` Attribut). |
| `darkIcon` | String | `bi bi-moon-stars-fill` | Die CSS-Klasse für das Icon im **Dark Mode**. (Alternativ über `icon:dark` Attribut). |

#### **Verwendung**

```html
<x-bs::theme-toggle class="me-2" />

<x-bs::theme-toggle 
    icon:light="bi-brightness-high" 
    icon:dark="bi-moon" 
    variant="primary"
>
    Design
</x-bs::theme-toggle>
```

#### **Funktionsweise (Clientseitige Logik)**

1.  **Priorität beim Laden:** Das Theme wird beim Laden der Seite basierend auf folgender Priorität gesetzt: **1. Serverseitige Session** \> **2. Lokale Speicherung** (`localStorage`) \> **3. System-Voreinstellung**.
2.  **Umschaltung:** Bei Klick auf den Button (`x-on:click`) wird das Theme (`data-bs-theme` auf dem `<html>`-Tag) gewechselt und die neue Einstellung im **`localStorage`** gespeichert.
3.  **Visualisierung:** Alpine.js (`x-show`) steuert die Sichtbarkeit des **Sonne-** oder **Mond-Icons** basierend auf dem aktuellen Theme-Status.