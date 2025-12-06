## Benachrichtigungen: Flash (Alerts) & Toasts 🔔

Dieses System bietet zwei Arten von Benachrichtigungen:

1.  **Flash (`<x-bs::flash>`):** Persistente Bootstrap **Alerts**, die meist oben im Content-Bereich angezeigt werden (Session-Flash oder Livewire Event).
2.  **Toasts (`<x-bs::toast>`):** Temporäre, nicht-blockierende Pop-up-Meldungen, die an einer fixen Position erscheinen.

Beide Systeme nutzen dieselben **Service-Klassen** für den Aufruf.

-----

### Zentraler Aufruf (Service Layer)

Unabhängig davon, ob du einen **Flash Alert** oder einen **Toast** anzeigen möchtest, nutzt du die entsprechenden **Fassaden** im Backend. Das System unterscheidet automatisch, ob die Nachricht über **Laravel Session** (nach Redirects) oder über **Livewire Events** (ohne Reload) ausgeliefert werden muss.

#### **Verfügbare Facades und Methoden**

| Benachrichtigung | Facade | Verwendung |
| :--- | :--- | :--- |
| **Persistenter Alert** | `\Nexus633\BootstrapUi\Facades\Flash` | Für wichtige Meldungen, die der Benutzer aktiv schließen muss. |
| **Temporärer Toast** | `\Nexus633\BootstrapUi\Facades\Toast` | Für schnelle, unaufdringliche Statusmeldungen. |

Beide Facades unterstützen die gleichen **Status-Methoden**:

| Methode | Beschreibung | Variant (Bootstrap-Klasse) |
| :--- | :--- | :--- |
| `success($message, $title = null)` | Erfolgreiche Operationen. | `success` |
| `danger($message, $title = null)` | Kritische Fehler oder Probleme. | `danger` |
| `warning($message, $title = null)` | Warnungen oder notwendige Hinweise. | `warning` |
| `info($message, $title = null)` | Allgemeine Informationen. | `info` |

**Beispiel für Controller (Flash Alert):**

```php
use Nexus633\BootstrapUi\Facades\Flash;

// Wird in der Session gespeichert und beim nächsten Request von <x-bs::flash> angezeigt
Flash::success('Deine Einstellungen wurden aktualisiert.');
return redirect()->back();
```

**Beispiel für Controller (Toast Pop-up):**

```php
use Nexus633\BootstrapUi\Facades\Toast;

// Wird in der Session gespeichert und beim nächsten Request von <x-bs::flash> angezeigt
Toast::success('Deine Einstellungen wurden aktualisiert.');
return redirect()->back();
```

**Beispiel für Livewire  (Flash Alert):**

```php
use Nexus633\BootstrapUi\Facades\Flash ;

// Feuert ein Event, das von <x-bs::flash> abgefangen wird
Flash ::info('Daten werden im Hintergrund verarbeitet.', 'Achtung');
```

**Beispiel für Livewire (Toast Pop-up):**

```php
use Nexus633\BootstrapUi\Facades\Toast;

// Feuert ein Event, das von <x-bs::toasts> abgefangen wird
Toast::info('Daten werden im Hintergrund verarbeitet.', 'Achtung');
```
-----

### Flash-Benachrichtigungen (Alerts)

Die Komponente `<x-bs::flash>` dient zur Anzeige von **persistente Bootstrap Alerts** (`.alert`) direkt im Seiteninhalt. Sie unterstützt Stacking (mehrere Alerts übereinander) und basiert auf der **`Flash` Facade**.

#### **Komponente: `<x-bs::flash>`**

Diese Komponente sollte **einmalig** an einer zentralen, prominenten Stelle im Layout platziert werden (z.B. direkt unter dem Navigationsbereich). Sie besitzt **keine Props** und nutzt Konfigurationswerte für Animation und Auto-Dismiss.

**Besonderheiten:**

  * **Session-Stacking:** Sie kann mehrere Meldungen anzeigen, die über die Session geflasht wurden (`session()->flash('bs-flash', [...])`).
  * **Legacy-Support:** Sie unterstützt auch ältere Flash-Keys wie `session('success')`, `session('warning')` etc.
  * **Auto-Dismiss:** Der `autoDismiss`-Wert aus der Konfiguration steuert, ob und nach wie vielen Millisekunden der Alert automatisch ausgeblendet wird.
  * **Livewire:** Neue Meldungen werden über das Event `@bs-flash-message.window` direkt zur Laufzeit hinzugefügt.

**Beispiel-Ausgabe:**

```html
<div class="container mt-4">
    <x-bs::flash /> {{-- Hier werden die persistenten Alerts angezeigt --}}

    </div>
```

-----

### Toast-Benachrichtigungen (Pop-ups)

Die Komponente `<x-bs::toast>` dient zur Anzeige von **temporären, nicht-blockierenden Pop-ups** an einer fixen Position des Bildschirms. Sie basiert auf der **`Toast` Facade**.

#### **Komponente: `<x-bs::toast>`**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `position` | String | `top-end` | Definiert die Platzierung des Toast-Containers auf dem Bildschirm (z.B. `top-center`, `bottom-start`). |

**Besonderheiten:**

  * **Feste Position:** Die Toasts bleiben dank `position-fixed` (mit `z-index: 1060`) immer sichtbar.
  * **Animation:** Die Toasts werden mit einer sanften Animation (z.B. `slideRight`, `slideUp`) passend zur `position` eingeblendet.
  * **Automatisches Ausblenden:** Die Dauer wird über die Konfiguration (`bootstrap-ui.toast.duration`) gesteuert.

**Platzierung (im Layout):**

```html
<body>
    <x-bs::toast position="top-end" /> {{-- Fester Container für Pop-ups --}}

    </body>
```