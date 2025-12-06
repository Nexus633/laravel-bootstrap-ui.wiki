## Globale Konfiguration: `config/bootstrap-ui.php` ⚙️

Nach der Veröffentlichung mit `php artisan vendor:publish --tag=bootstrap-ui-config` kannst du das Standardverhalten deiner Benachrichtigungskomponenten (`<x-bs::toasts>` und `<x-bs::flash>`) global anpassen.

---

### **Toast-Einstellungen (Temporäre Pop-ups)**

Dieser Abschnitt steuert die Standardeinstellungen für die **`<x-bs::toasts>`**-Komponente.

| Schlüssel | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `position` | String | `'top-end'` | Definiert die **Standardposition** der Toasts auf dem Bildschirm. Optionen sind z.B.: `top-start`, `top-center`, `bottom-end`, `middle-center`. |
| `duration` | Integer | `5000` | Definiert, wie lange ein Toast **sichtbar** bleibt (in Millisekunden). Setze den Wert auf `0`, um die Toasts **manuell schließbar** zu machen (sie bleiben, bis sie geklickt werden). |
| `animate` | Bool | `true` | Steuert, ob die sanften **Ein-/Ausblend-Animationen** beim Erscheinen der Toasts aktiv sein sollen. |

---

### **Flash-Einstellungen (Persistente Alerts)**

Dieser Abschnitt steuert das Verhalten der **`<x-bs::flash>`**-Komponente (die permanenten Alerts).

| Schlüssel | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `auto_dismiss` | Integer | `0` | Definiert, ob Alerts **automatisch verschwinden** sollen. Der Wert `0` bedeutet **manuelles Schließen** durch den Benutzer. Ein Wert größer als `0` (z.B. `5000`) gibt die Verzögerung in Millisekunden an. |
| `animate` | Bool | `true` | Steuert, ob die **Ein-/Ausblend-Animationen** beim Erscheinen und Schließen der Alerts aktiv sein sollen. |
| `animate_class.enter` | String | `'alert-enter'` | Die **CSS-Klasse**, die beim **Einblenden** des Alerts hinzugefügt wird (für die Enter-Animation). |
| `animate_class.leave` | String | `'alert-hiding'` | Die **CSS-Klasse**, die beim **Ausblenden/Schließen** des Alerts hinzugefügt wird, um die Leave-Animation zu steuern. |