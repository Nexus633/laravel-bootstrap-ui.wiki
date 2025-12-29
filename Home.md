Verstanden! Ich habe die Emojis nun **in den Link-Text** integriert. Das bedeutet, dass der gesamte Text inklusive Emoji klickbar ist.

Hier ist der Code für deine **Home** Seite in der GitHub Wiki:

# Willkommen bei den Bootstrap 5 Livewire Components 👋

Diese Bibliothek bietet dir einen kompletten Satz an **Laravel Blade Komponenten**, die **Bootstrap 5** und **Livewire 3** nahtlos verbinden.

Das Ziel ist maximale **Developer Experience (DX)**: Nutze native Bootstrap-Elemente, die sich automatisch reaktiv verhalten, ohne dass du dich um JavaScript-Event-Listener, DOM-Diffing-Probleme oder komplexe HTML-Strukturen kümmern musst.

Entwickelt für **Laravel 12** und **Livewire 3.x**.

---

## 🎨 Design-Philosophie: "It's just Bootstrap"

Du musst keine neue "Sprache" lernen. Diese Bibliothek ist ein Wrapper um das Standard-Bootstrap 5 CSS.

* **Farben:** Wo immer du eine Farbe angeben kannst (z.B. bei Buttons, Alerts oder Charts), nutzen wir die Standard Bootstrap-Namen: `primary`, `danger`, `success`, `warning`, `info`, `dark`, `light`.
* **Größen:** Attribute wie `size="lg"` oder `size="sm"` übersetzen direkt in Klassen wie `.btn-lg` oder `.form-control-sm`.
* **Klassen:** Du kannst jederzeit `class="..."` hinzufügen. Deine Klassen werden intelligent mit den Standard-Klassen der Komponente gemerged.

### Besonderheit bei Charts 📊
Bei den Charts nutzen wir einen speziellen Prefix, um Bootstrap-Variablen im JavaScript verfügbar zu machen:
`backgroundColor => 'bs:primary'` (Löst automatisch die korrekte HEX-Farbe aus dem CSS-Theme auf).

---

## 📚 Komponenten-Übersicht

### 🚀 Start & Konfiguration
Die Basis für dein Projekt.
* **[[Installation & Assets 🚀|01.-Installation-&-Assets-📦]]** – Einbindung von `x-bs::head` und `x-bs::scripts`.
* **[[Config|01.1-Config]]** – Globale Einstellungen (Editor, Toast-Positionen, etc.).
* **[[Theme Toggle 🌓|01.2-Theme-Toggle-🌓]]** – Dark/Light Mode Switcher.
* **[[Icons 💎|01.3-Icons-💎]]** – Einbindung von Bootstrap Icons (oder FontAwesome).

### 📐 Layout & Struktur
Baue das Grundgerüst deiner Anwendung.
* **[[Grid System ▦|02.-Grid-System-▦]]** – `Row`, `Col` und `Container`.
* **[Layout & App-Shell 🖼️](https://github.com/Nexus633/laravel-bootstrap-ui/wiki/02.1-Layout-&-App%E2%80%90Shell-%F0%9F%96%BC%EF%B8%8F)** – Wrapper für Admin-Dashboards.
* **[[Sidebar 📑|02.2-Sidebar-📑]]** – Responsive Seitenleiste.
* **[[Navbar 🧭|02.3-Navbar-🧭]]** – Obere Navigationsleiste.
* **[[Offcanvas 🚪|02.4-Offcanvas-🚪]]** – Slide-in Menüs.
* **[[Divider (Trennlinien) ➗|02.5-Divider-(Trennlinien)-➗]]** – Horizontale und vertikale Trenner.

### ✍️ Typografie & Links
Textgestaltung leicht gemacht.
* **[[Typography (Text) 📝|03.-Typography-(Text)-📝]]** – Polymorphe Text-Komponente (`h1`, `lead`, `truncate`).
* **[[Link (Hyperlink) 🔗|03.1-Link-(Hyperlink)-🔗]]** – Smarte Links mit Farb- und Icon-Support.
* **[[Figure 🖼️|03.2-Figure-🖼️]]** – Bilder mit Bildunterschriften.

### 🔘 Buttons & Actions
Interaktive Elemente.
* **[[Buttons 🖱️|04.-Buttons-🖱️]]** – Buttons mit Loading-States.
* **[[Button Groups 🖇️|04.1-Button-Groups-🖇️]]** – Gruppierte Buttons.
* **[[Copy Button 📋|04.2-Copy-Button-📋]]** – "In Zwischenablage kopieren"-Funktion.
* **[[Close Button ✖️|04.3-Close-Button-✖️]]** – Schließen-Icon für Modals/Alerts.

### 📝 Formulare (Basis)
Reaktive Eingabefelder mit `wire:model` Support.
* **[[Inputs ⌨️|05.-Inputs-⌨️]]** – Text, Textarea, Email, Number.
* **[[Inputs Group 🧩|05.1-Inputs-Group-🧩]]** – Vorangestellte/Nachgestellte Addons.
* **[[Passwort Feld 🔒|05.2-Passwort-Feld-🔒]]** – Mit "Auge"-Toggle.
* **[[Select & Dropdown 🔽|05.3-Select-&-Dropdown-🔽]]** – Native Selects und Dropdown-Menüs.
* **[[Checks & Radios ☑️|05.4-Checks-&-Radios-☑️]]** – Checkboxen, Radios und Switches.
* **[[Range 🎚️|05.5-Range-🎚️]]** – Schieberegler.
* **[[File Upload ☁️|05.6-File-Upload-☁️]]** – Datei-Uploads.

### 🎨 Formulare (Erweitert)
Komplexe Eingabemethoden.
* **[[Editor (WYSIWYG) 📄|06.-Editor-(WYSIWYG)-📄]]** – Quill.js Integration.
* **[[Date Picker 📅|06.1-Date-Picker-📅]]** – Datumsauswahl.
* **[[Time Picker ⏰|06.2-Time-Picker-⏰]]** – Zeitauswahl.
* **[[Color Picker 🌈|06.3-Color-Picker-🌈]]** – Farbwahl (Input & Text).
* **[[Autocomplete 🔍|06.4-Autocomplete-🔍]]** – Typeahead (Input & Text).

### 🗂️ Datenanzeige (Container)
Gruppierung von Inhalten.
* **[[Card 🃏|07.-Card-🃏]]** – Die klassische Bootstrap Card.
* **[[Metric Card 📈|07.1-Metric-Card-📈]]** – KPI-Karten für Dashboards.
* **[Key-Value-Box (KVB) 🗂️](https://github.com/Nexus633/laravel-bootstrap-ui/wiki/07.2-Key%E2%80%90Value%E2%80%90Box-(KVB)-%F0%9F%97%82%EF%B8%8F)** – Definierte Listen (Label + Wert).
* **[[List Groups 📃|07.3-List-Groups-📃]]** – Listenansichten.
* **[[Accordion 🪗|07.4-Accordion-🪗]]** – Aufklappbare Bereiche.
* **[[Collapse & Toggle ↕️|07.5-Collapse-&-Toggle-↕️]]** – Einfaches Ein-/Ausblenden.

### 📊 Datenanzeige (Visualisierung)
Daten ansprechend aufbereiten.
* **[[Table ▦|08.-Table-▦]]** – Tabellen-Styling.
* **[[WithSorting Trait 🔃|08.1-WithSorting-Trait-🔃]]** – Sortierlogik für Tabellen.
* **[[Avatar 👤|08.2-Avatar-👤]]** – Benutzerbilder und Initialen.
* **[[Timeline ⏱️|08.3-Timeline-⏱️]]** – Zeitstrahl-Darstellung.
* **[[Charts 🥧|08.4-Charts-🥧]]** – Chart.js Diagramme (Bar, Line, Pie, Doughnut).
* **[[Empty State 🍃|08.5-Empty-State-🍃]]** – Platzhalter für leere Daten.
* **[[Treeview 🌳|08.6-Treeview-🌳]]** – Rekursive Dateibaum-Darstellung.
* **[[Code-Block 💻|08.7-Code-Block-💻]]** – Darstellung von Code ausschnitten.

### 🔔 Feedback & Overlay
Benutzer informieren.
* **[[Alerts & Badges 🏷️|09.-Alerts-&-Badges-🏷]]** – Statische Hinweise.
* **[[Toasts & Flash 🍞|09.1-Toasts-&-Flash-🍞]]** – Popups und Session-Flash-Messages.
* **[[Modal 🪟|09.2-Modal-🪟]]** – Dialogfenster.
* **[[Popover & Tooltip 💬|09.3-Popover-&-Tooltip-💬]]** – Kleine Hinweisboxen.
* **[[Progress 🔋|09.4-Progress-🔋]]** – Ladebalken.
* **[[Spinner 🔄|09.5-Spinner-🔄]]** – Ladeanimationen.
* **[[Placeholder 🌫️|09.6-Placeholder-🌫️]]** – Skeleton Loading Screens.

### 🧭 Navigation & Stepper
Führe den Benutzer durch die App.
* **[[Navigations- und Tab-System 📑|10.-Navigations‐-und-Tab‐System-📑]]** – Tabs und Pills.
* **[[Breadcrumb Navigation 🍞|10.1-Breadcrumb-Navigation-🍞]]** – Brotkrumen-Pfad.
* **[[Stepper Wizard 👣|10.2-Stepper-Wizard-👣]]** – Mehrschrittige Formulare.
* **[[Paginierung (Pagination) 🔢|10.3-Paginierung-(Pagination)-🔢]]** – Seitenwahl.
* **[[WithBootstrapUiPagination Trait 🔧|10.3.1-WithBootstrapUiPagination-Trait-🔧]]** – Livewire Pagination.
* **[[Scrollspy 🕵️|10.4-Scrollspy-🕵]]** – Inhaltsverzeichnis-Navigation.
* **[[Carousel 🎠|10.5-Carousel-🎠]]** – Slider.

### ⚡ Interaktion & Shortcuts
Erweiterte UX Features.
* **[[Shortcuts (Hotkeys) ⌨️|11.-Shortcuts-(Hotkeys)-⌨️]]** – Tastaturkürzel definieren.
* **[[Keyboard Shortcut (Kbd) 🎹|11.1-Keyboard-Shortcut-(Kbd)-🎹]]** – Visuelle Tasten-Darstellung.
* **[Kontext-Menü 🖱️](https://github.com/Nexus633/laravel-bootstrap-ui/wiki/11.2-Kontext%E2%80%90Men%C3%BC-%F0%9F%96%B1%EF%B8%8F)** – Rechtsklick-Menüs.

---

## Schnelleinstieg

Installiere das Paket und binde die Assets in deinem Layout ein:

```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}" data-bs-theme="light">
<head>
    <meta charset="utf-8">
    <title>Meine App</title>
    
    {{-- CSS & Theme Script --}}
    <x-bs::head />
    {{-- 
        optional mit editor
        <x-bs::head :editor="true" />
    --}}
</head>
<body>

    <x-bs::container class="py-5">
        <x-bs::alert type="success" dismissible>
            <h4 class="alert-heading">Installation erfolgreich! 🚀</h4>
            <p>Du kannst jetzt loslegen.</p>
        </x-bs::alert>
        
        {{ $slot }}
    </x-bs::container>

    {{-- JS (Bootstrap, Alpine, Livewire Support) --}}
    <x-bs::scripts />

    {{-- 
        optional mit editor und/oder charts
        <x-bs::scripts :editor="false" :charts="false"/>
    --}}
</body>
</html>