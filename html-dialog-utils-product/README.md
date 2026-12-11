### ReadOnlyModeListener

This JSF PhaseListener can be used in any HTML Dialog to make parts or the entire form not editable without adding extra controls to the JSF UI components.

Imagine an everyday use case such as an approval process. The first step will show an editable form to fill in all the required information. In the next step, the same form appears in read-only mode, so the user will verify the entered information and then decide whether to approve or decline the request.

The **ReadOnlyModeListener** walks the child components inside a selected container and applies read-only behavior:
* supported input components and links are disabled
* supported JSF command and outcome-target buttons are hidden by default
* PrimeFaces data tables are made non-editable
* PrimeFaces text editors are made read-only
* components with the style class `doNotRenderInReadOnlyMode` are hidden
* components with the style class `doNotDisable` are left unchanged by the listener

## Demo

The demo uses sample car data to show the same HTML Dialog in editable and read-only modes. It does not save data or make an approval decision.

1. On the first screen, enter sample data. Select **Add new Car owner** to add a row, then enter an owner and date.

   ![Editable HTML Dialog](images/EditableHtmlDialog.png)

2. Select **Proceed**. The same dialog appears with the values you entered, but its inputs are disabled and the add-row button is hidden. Select **Proceed** again to finish the demo.

   ![Read-only HTML Dialog](images/Read-OnlyHtmlDialog.png)

The **Proceed** button stays available because it has the `doNotDisable` style class.

## Setup

1. Add a field named `readOnlyListener` of type `com.axonivy.htmldialog.util.ReadOnlyModeListener` to your dialog data class.

2. Initialize it in the dialog start logic. Pass the ID of the form or other container to control, and a Boolean that indicates whether this view is read-only:

   ```ivy
   import com.axonivy.htmldialog.util.ReadOnlyModeListener;

   in.readOnlyListener = new ReadOnlyModeListener("form", in.isReadOnly);
   ```

   In this example, `in.isReadOnly` is a Boolean field in the dialog data. Use your workflow's read-only flag in its place.

3. Bind the listener in the dialog XHTML:

   ```xhtml
   <f:phaseListener binding="#{data.readOnlyListener}" />
   ```

The no-argument constructor uses the container ID `form` and leaves the listener disabled. You can enable it with `setEnabled(true)` (or the IvyScript property `enabled = true`) and change the container with `setContainerId("myForm")`.
