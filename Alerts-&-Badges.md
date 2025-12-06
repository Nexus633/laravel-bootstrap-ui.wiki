## Statische Hinweise & Statusanzeigen

Dieses Kapitel behandelt die Komponenten zur Anzeige von statischen Nachrichten (`Alert`) und kleinen, dekorativen Status-Markierungen (`Badge`).

### **Alert (`<x-bs::alert>`)**

Die Alert-Komponente dient zur Erstellung von standardisierten, farbigen Bootstrap-Hinweisfeldern. Sie vereinfacht die Handhabung von **Icons** und der **Schließen-Funktion**.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `variant` | String | `primary` | Die Farbe des Alerts (`success`, `danger`, `warning`, `info`, `primary`, etc.). Unterstützt `error` als Alias für `danger`. |
| `dismissible` | Bool | `false` | Fügt einen **Schließen-Button** hinzu, sodass der Alert vom Benutzer ausgeblendet werden kann. |
| `icon` | String | *Automatisch* | Eine **Bootstrap Icon-Klasse**, die links neben dem Inhalt angezeigt wird. Wird automatisch anhand der `variant` gewählt, falls nicht gesetzt. |

#### **Automatische Icon-Zuweisung**

Die Komponente wählt automatisch ein passendes Icon für gängige Varianten:

  * `success`: $\rightarrow$ **`bi-check-circle-fill`**
  * `danger`/`error`: $\rightarrow$ **`bi-exclamation-triangle-fill`**
  * `warning`: $\rightarrow$ **`bi-exclamation-circle-fill`**
  * `info`/`primary`/`default`: $\rightarrow$ **`bi-info-circle-fill`**

#### **Verwendung**

```html
<x-bs::alert variant="success">
    Die Daten wurden erfolgreich gespeichert.
</x-bs::alert>

<x-bs::alert variant="warning" dismissible>
    Bitte überprüfen Sie die Adresse, bevor Sie fortfahren.
</x-bs::alert>

<x-bs::alert variant="danger" icon="bi bi-x-octagon-fill">
    Ein kritischer Fehler ist aufgetreten.
</x-bs::alert>
```

-----

### **Badge (`<x-bs::badge>`)**

Die Badge-Komponente erzeugt kleine, runde oder rechteckige Status-Etiketten. Sie ist darauf ausgelegt, leicht in andere Elemente (wie Buttons oder Listen) eingebettet zu werden.

#### **Verfügbare Eigenschaften (`@props`)**

| Eigenschaft | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `type` | String | `danger` | Die Farbe des Badges (z.B. `primary`, `success`, `dark`). |
| `pill` | Bool | `false` | Verleiht dem Badge abgerundete Ecken (`.rounded-pill`). |
| `dot` | Bool | `false` | Zeigt das Badge als kleinen, farbigen Punkt (ohne sichtbaren Text) an. |
| `border` | Bool | `false` | Fügt einen weißen Rand hinzu (`.border .border-light`). |
| `position` | String | `null` | Positioniert das Badge relativ zum Elternelement (`top-start`, `top-end`, `bottom-start`, `bottom-end`). **Erfordert, dass das Elternelement `.position-relative` besitzt.** |

#### **Verwendung**

```html
<span class="fs-4">
    Status: 
    <x-bs::badge type="success">Aktiv</x-bs::badge>
</span>

<x-bs::badge type="info" pill>
    Neu
</x-bs::badge>

<x-bs::badge type="danger" dot>
    {{-- Der Text dient als Screenreader-Hilfe --}}
    Ungelesene Nachrichten
</x-bs::badge>
```

-----

### **Badge in Kombination mit Button**

Um ein Badge mithilfe des `position`-Props korrekt relativ zu deiner **`<x-bs::button>`**-Komponente zu positionieren, muss der `relative`-Prop der Button-Komponente verwendet werden.

#### **Button-Prop (`relative`)**

Der neue Prop **`relative`** in der Button-Komponente fügt die notwendige Bootstrap-Klasse **`.position-relative`** hinzu, damit die absolute Positionierung des Badges funktioniert.

#### **Beispiel: Button mit Badge-Zähler**

```html
<x-bs::button variant="primary" relative>
    {{-- Der Button braucht position-relative --}}
    Nachrichten

    <x-bs::badge type="danger" position="top-end" pill border>
        3
    </x-bs::badge>
</x-bs::button>

<x-bs::button variant="outline-dark" relative>
    {{-- Button mit Dot-Badge --}}
    <x-bs::icon name="bell" />
    
    <x-bs::badge type="warning" position="top-end" dot border>
        Wichtige Benachrichtigung
    </x-bs::badge>
</x-bs::button>
```