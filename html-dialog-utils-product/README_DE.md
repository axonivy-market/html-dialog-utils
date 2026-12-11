### ReadOnlyModeListener

Dieser JSF-PhaseListener kann in jedem HTML-Dialog verwendet werden, um Teile oder das gesamte Formular schreibgeschützt anzuzeigen, ohne jede JSF-UI-Komponente einzeln konfigurieren zu müssen.

Ein typischer Anwendungsfall ist ein Genehmigungsprozess: Im ersten Schritt füllt ein Benutzer ein Formular aus. Im nächsten Schritt wird dasselbe Formular mit den eingegebenen Daten schreibgeschützt angezeigt, damit diese geprüft werden können.

Der **ReadOnlyModeListener** durchläuft die untergeordneten Komponenten eines ausgewählten Containers und wendet den schreibgeschützten Zustand an:
* Unterstützte Eingabe- und Link-Komponenten werden deaktiviert.
* Unterstützte JSF-Command- und Outcome-Target-Buttons werden standardmäßig ausgeblendet.
* PrimeFaces-Datentabellen werden nicht bearbeitbar gemacht.
* PrimeFaces-Texteditoren werden schreibgeschützt.
* Komponenten mit der Style-Klasse `doNotRenderInReadOnlyMode` werden ausgeblendet.
* Komponenten mit der Style-Klasse `doNotDisable` lässt der Listener unverändert.

## Demo

Die Demo verwendet Beispieldaten zu Autos, um denselben HTML-Dialog zuerst bearbeitbar und danach schreibgeschützt anzuzeigen. Sie speichert keine Daten und trifft keine Genehmigungsentscheidung.

1. Gib auf dem ersten Bildschirm Beispieldaten ein. Wähle **Add new Car owner**, um eine Zeile hinzuzufügen, und trage anschließend einen Besitzer und ein Datum ein.

   ![Bearbeitbarer HTML-Dialog](images/EditableHtmlDialog.png)

2. Wähle **Proceed**. Derselbe Dialog zeigt nun die eingegebenen Werte an, aber die Eingaben sind deaktiviert und die Schaltfläche zum Hinzufügen ist ausgeblendet. Wähle erneut **Proceed**, um die Demo zu beenden.

   ![Schreibgeschützter HTML-Dialog](images/Read-OnlyHtmlDialog.png)

Die Schaltfläche **Proceed** bleibt verfügbar, weil sie die Style-Klasse `doNotDisable` verwendet.

## Einrichtung

1. Füge der Dialogdatenklasse ein Feld namens `readOnlyListener` mit dem Typ `com.axonivy.htmldialog.util.ReadOnlyModeListener` hinzu.

2. Initialisiere den Listener in der Startlogik des Dialogs. Übergib die ID des Formulars oder eines anderen Containers sowie einen Boolean-Wert, der angibt, ob diese Ansicht schreibgeschützt ist:

   ```ivy
   import com.axonivy.htmldialog.util.ReadOnlyModeListener;

   in.readOnlyListener = new ReadOnlyModeListener("form", in.isReadOnly);
   ```

   In diesem Beispiel ist `in.isReadOnly` ein Boolean-Feld der Dialogdaten. Ersetze es durch das entsprechende Kennzeichen deines Workflows.

3. Binde den Listener im XHTML des Dialogs ein:

   ```xhtml
   <f:phaseListener binding="#{data.readOnlyListener}" />
   ```

Der parameterlose Konstruktor verwendet standardmäßig die Container-ID `form`; der Listener ist zunächst deaktiviert. Mit `setEnabled(true)` (oder der IvyScript-Property `enabled = true`) kannst du ihn aktivieren. Mit `setContainerId("myForm")` lässt sich eine andere Container-ID festlegen.
