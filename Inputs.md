````markdown
# Inputs & Form Controls

Die Input-Komponenten sind Wrapper um die Standard Bootstrap 5 Form-Controls. Sie wurden entwickelt, um redundanten Code zu reduzieren: **Label**, **Input**, **Fehlermeldung**, **Hilfetext** und **Validierungs-Klassen** werden automatisch generiert.

## Verfügbare Komponenten

* `x-bs::input` – Der Allrounder (Text, Email, Date, etc.)
* `x-bs::password` – Passwort-Feld.
* `x-bs::input-group` – Wrapper für komplexe Gruppen.
* `x-bs::input-group.text` – Innerhalb von komplexen Gruppen.

---

## 🚀 Basic Usage

Ein einfaches Eingabefeld. Das `type`-Attribut ist standardmäßig `text`.

```html
<x-bs::input name="username" label="Benutzername" wire:model="username" />

<x-bs::input 
    name="email" 
    type="email" 
    label="E-Mail Adresse" 
    hint="Wir teilen deine Mail nicht." 
    size="lg"
    wire:model="email" 
/>
````

### Automatische Fehlerbehandlung

Wenn Validierungsfehler auftreten (z.B. via `$this->validate()`), passiert folgendes automatisch:

1.  Das Feld erhält die Klasse `.is-invalid` (roter Rahmen).
2.  Die Fehlermeldung erscheint unter dem Feld als `.invalid-feedback`.

-----

## 🎨 Addons & Icons (Prepend & Append)

Du kannst Texte oder **Icons** direkt vor oder nach dem Input einfügen, ohne eine separate `input-group` schreiben zu müssen.

### Text Addons

Nutze `prepend` oder `append` für einfachen Text (z.B. Währungen oder Zeichen).

```html
<x-bs::input name="price" label="Preis" append="€" wire:model="price" />
<x-bs::input name="handle" label="Twitter" prepend="@" wire:model="handle" />
```

### Icon Addons

Nutze die Attribute **`icon:prepend`** oder **`icon:append`**, um Bootstrap-Icons einzufügen. Übergib dabei einfach den Namen des Icons (ohne `bi-`).

```html
<x-bs::input 
    name="email" 
    label="E-Mail" 
    icon:prepend="envelope" 
    wire:model="email" 
/>

<x-bs::input 
    name="search" 
    placeholder="Suchen..." 
    icon:append="search" 
    wire:model.live="search" 
/>
```

-----

## ⚡ Der `simple` Modus

Das Attribut `simple` ist essenziell, wenn du Inputs innerhalb von komplexen **Input-Groups** oder eigenen Layouts verwendest.

  * `simple="true"`: Rendert **nur** das `<input>`-Element (mit `form-control` Klasse). Es wird kein Container, kein Label und keine Fehlermeldung drumherum gebaut.

**Beispiel in einer Gruppe:**

```html
<x-bs::input-group label="Voller Name">
    <x-bs::input name="first_name" placeholder="Vorname" simple wire:model="first" />
    <x-bs::input name="last_name" placeholder="Nachname" simple wire:model="last" />
</x-bs::input-group>
```

```html
<x-bs::input-group label="E-Mail Adresse">
    <x-bs::input name="suffix" placeholder="name" simple wire:model="suffix" />
    <x-bs::input-group.text>@</x-bs::input-group.text>
    <x-bs::input name="domain" placeholder="example.com" simple wire:model="domain" />
</x-bs::input-group>
```

-----

## ⚙️ Attribute Referenz

Die Komponente akzeptiert folgende definierte Props. Alle anderen Attribute (wie `wire:model`, `disabled`, `readonly`, `placeholder`) werden direkt an das HTML-Input-Tag durchgereicht.

| Attribut | Typ | Standard | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | `string` | **Pflicht**\* | Der technische Name des Feldes (wichtig für ID-Generierung). |
| `label` | `string` | `null` | Beschriftung über dem Feld. Wenn `null`, wird kein Label gerendert. |
| `type` | `string` | `'text'` | HTML-Input-Typ (z.B. `email`, `password`, `date`, `number`). |
| `hint` | `string` | `null` | Kleiner Hilfetext unter dem Input (Bootstrap `form-text`), z.B. für Format-Hinweise. |
| `prepend` | `string` | `null` | Fügt einen Text *vor* dem Feld ein (z.B. `@`). |
| `append` | `string` | `null` | Fügt einen Text *nach* dem Feld ein (z.B. `€`). |
| `icon:prepend` | `string` | `null` | Fügt ein Bootstrap-Icon *vor* dem Feld ein (z.B. `'envelope'`). |
| `icon:append` | `string` | `null` | Fügt ein Bootstrap-Icon *nach* dem Feld ein (z.B. `'check'`). |
| `size` | `string` | `null` | Steuert die Größe. Optionen: `'sm'` (klein), `'lg'` (groß). |
| `simple` | `bool` | `false` | Wenn `true`, werden Label, Container, Hint und Error-Message weggelassen. |

*\*Das `name` Attribut wird oft implizit benötigt, um `id` und `for` Attribute für Labels korrekt zu verknüpfen.*

```
```