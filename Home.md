# Willkommen bei den Bootstrap 5 Livewire Components

Diese Bibliothek bietet dir einen Satz an **Laravel Blade Komponenten**, die **Bootstrap 5** und **Livewire 3** nahtlos verbinden. Das Ziel ist maximale Developer Experience (DX): Nutze native Bootstrap-Elemente, die sich automatisch reaktiv verhalten, ohne dass du dich um JavaScript-Event-Listener oder DOM-Diffing-Probleme kümmern musst.

Entwickelt für **Laravel 12** und **Livewire 3.x**.

-----

## 🎨 Design-Philosophie: "It's just Bootstrap"

Du musst keine neue "Sprache" lernen. Diese Bibliothek ist ein Wrapper um das Standard-Bootstrap 5 CSS.

  * **Farben:** Wo immer du eine Farbe angeben kannst (z.B. bei Buttons, Alerts oder Charts), nutzen wir die Standard Bootstrap-Namen: `primary`, `danger`, `success`, `warning`, `info`, `dark`, `light`.
  * **Größen:** Attribute wie `size="lg"` oder `size="sm"` übersetzen direkt in Klassen wie `.btn-lg` oder `.form-control-sm`.
  * **Klassen:** Du kannst jederzeit `class="..."` hinzufügen. Deine Klassen werden intelligent mit den Standard-Klassen der Komponente gemerged (mittels `AllowAttributes`).

### Besonderheit bei Charts

Bei den Charts nutzen wir einen speziellen Prefix, um Bootstrap-Variablen im JavaScript verfügbar zu machen:
`backgroundColor => 'bs:primary'` (Löst automatisch die korrekte HEX-Farbe aus dem Bootstrap-Theme auf).

-----

## 📚 Komponenten-Übersicht

Hier findest du die Dokumentation zu den einzelnen Modulen.

### 📊 Data Visualization

Vollständig reaktive Charts (basierend auf Chart.js), die "flackerfrei" mit Livewire-Updates umgehen.

  * **[[Charts]]** – Anleitung für `x-bs::chart.bar`, `line`, `doughnut` und `pie`.

### 📝 Formulare & Inputs

Alle Formularfelder unterstützen `wire:model.live` und natives Debouncing.

  * **[[Inputs]]** – Text, Passwort, Range, Textarea und Input-Groups.
  * **[[Select & Dropdown]]** – Select-Felder und Dropdown-Menüs.
  * **[[Checks & Radios]]** – Checkboxen, Radio-Buttons und Switches.
  * **[[Range]]** – Range-Slider.

### 🔔 Feedback & Notifications

Globales Benachrichtigungssystem.

  * **[[Toasts & Flash]]** – Globale Benachrichtigungen via Facade (`Toast::info(...)`) und Session-Flash.
  * **[[Alerts & Badges]]** – Statische Hinweise und Status-Badges.

### 🧱 UI & Layout

Strukturierung deiner Anwendung.

  * **[[Grid System]]** – `Row`, `Col` und `Container` (vereinfachte Syntax).
  * **[[Buttons]]** – Buttons mit automatischem Loading-State.
  * **[[Theme Toggle]]** – Dark/Light Mode Switcher.
  * **[[Cards]]** – Container für Inhalte.
  * **[[Icons]]** – Icons für Inhalte.

### ⚙️ Setup & Core

  * **[[Installation & Assets]]** – Einbindung von `x-bs::head` und `x-bs::scripts`.
  * **[[Config]]** – Konfigurationen und Einstellungen

-----

## Schnelleinstieg

Installiere das Paket und binde die Assets in deinem Layout ein:

```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}" data-bs-theme="light">
<head>
    <x-bs::head />
</head>
<body>

    <x-bs::container class="mt-5">
        <x-bs::alert type="success">
            Installation erfolgreich!
        </x-bs::alert>
        
        {{ $slot }}
    </x-bs::container>

    <x-bs::scripts />
</body>
</html>
```