## Installation & Assets 📦

Dieses Kapitel beschreibt die notwendigen Schritte, um das `nexus633/laravel-bootstrap-ui`-Paket zu installieren und die globalen Komponenten (`x-bs::head` und `x-bs::scripts`) in dein Haupt-Layout zu integrieren.

### **Paket-Installation (Composer)**

Installiere das Paket über Composer:

```bash
composer require nexus633/laravel-bootstrap-ui
```

### **Assets einrichten (Optional, aber empfohlen für Produktion)**

Das Paket liefert Bootstrap, Alpine.js und die notwendige Theme-Toggle-Logik über interne Routen aus (Zero-Config). Für eine optimale Performance und Stabilität in der Produktion wird jedoch empfohlen, die Assets einmalig in den `public`-Ordner zu veröffentlichen:

```bash
php artisan vendor:publish --tag=bootstrap-ui-assets
```

### **Konfiguration (Optional)**

Wenn du die Standardwerte der Komponenten (z.B. Position, Dauer der Toasts oder Animationen der Flash-Messages) anpassen möchtest, kannst du die Konfigurationsdatei veröffentlichen:

```bash
php artisan vendor:publish --tag=bootstrap-ui-config
```

Die Datei `config/bootstrap-ui.php` wird erzeugt und kann anschließend bearbeitet werden.

### **Setup: Einbindung in das Haupt-Layout**

Die beiden Komponenten **`<x-bs::head>`** und **`<x-bs::scripts>`** sind für die korrekte Funktion des gesamten UI-Kits erforderlich. Sie müssen dein aktuelles Layout ersetzen oder ergänzen, da sie die **CSS-Dateien (Bootstrap)** und die **JavaScript-Dateien (Alpine/Bootstrap JS)** laden.

**Wichtig:** Füge zusätzlich die globalen Benachrichtigungskomponenten (`<x-bs::flash>` und `<x-bs::toasts>`) in den `<body>` ein, um sicherzustellen, dass Flash- und Toast-Nachrichten auf jeder Seite angezeigt werden können.

#### **Hinweis zur Chart-Bibliothek (Ladeoptimierung)**

Um die Chart-Bibliothek (z.B. Chart.js) nicht unnötig auf jeder Seite zu laden, muss das Flag **`charts="true"`** an die `<x-bs::scripts>`-Komponente übergeben werden. Es wird empfohlen, dies über eine PHP-Variable zu steuern, die nur auf den Seiten gesetzt wird, auf denen Charts benötigt werden (z.B. `:charts="isset($loadCharts) && $loadCharts"`).

#### **Beispiel für dein Haupt-Layout**

```html
<!doctype html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ $title ?? 'Page Title' }}</title>

    {{-- WICHTIG: Lädt CSS und die Theme-Logik --}}
    <x-bs::head /> 
</head>
<body>

    {{-- GLOBALE BENACHRICHTIGUNGS-CONTAINER --}}
    <x-bs::flash />  {{-- Persistente Alerts --}}
    <x-bs::toasts /> {{-- Temporäre Pop-ups --}}

    {{ $slot }}

    {{-- WICHTIG: Lädt JS (Bootstrap, Alpine, Livewire-Entanglements) --}}
    <x-bs::scripts :charts="isset($loadCharts) && $loadCharts" />
</body>
</html>
```

| Komponente | Platzierung | Inhalt |
| :--- | :--- | :--- |
| **`<x-bs::head>`** | Im `<head>`-Bereich. | Lädt Bootstrap CSS, Styles für Icons und die notwendige **JavaScript-Logik zur Verhinderung des Theme-Flackerns**. |
| **`<x-bs::flash>`** | Am Anfang des `<body>`. | Container für die persistenten **Flash Alerts** [[Toasts-&-Flash]]. |
| **`<x-bs::toasts>`** | Am Anfang des `<body>`. | Container für die temporären **Toast-Benachrichtigungen** [[Toasts-&-Flash]]. |
| **`<x-bs::scripts>`** | Vor dem schließenden `</body>`-Tag. | Lädt Bootstrap JavaScript Bundle, Alpine.js und eventuell Livewire-Abhängigkeiten. **Optionales Flag `charts="true"`** für das Laden von Chart-Bibliotheken. |