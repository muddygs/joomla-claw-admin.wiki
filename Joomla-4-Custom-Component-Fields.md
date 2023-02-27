# Dev notes on creating a custom Joomla 4 MVC custom field

> Assumption: extending an existing field class

The BIG key is setting the namespace in the form or filter_form XML file. This is accomplished by adding the
`addfieldprefix` attribute to the `form` tag. There are programmatic ways of doing this via 
[FormHelper](https://api.joomla.org/cms-4/classes/Joomla-CMS-Form-FormHelper.html), but unless you are
managing forms programmatically, the easiest method is to set the namespace of custom fields in the form XML
directly with this attribute. (See [syncPaths()](https://github.com/joomla/joomla-cms/blob/e3f21ebcd6fa4b4ba0c4f95409cc58d9a878ca3b/libraries/src/Form/Form.php#L1556))

Another advantage: database access! After the model is initialized in __construct, so is the database. You
will be able to make use of `$this->getDatabase()` in your field code.

In this repository's code, the base namespace for the admin interface is `ClawCorp\Component\Claw\Administrator`.
Therefore, we are using the namespace `ClawCorp\Component\Claw\Administrator\Field` to scope our custom fields.

The PHP for the custom fields are placed in `administrator/components/com_claw/src/Field`. The filename should be
the same as the custom field class (e.g., NameOfFieldTypeField.php).

**NOTE: ** The class name adds `Field` to the name used in the form/filter XML. This is how MVC scope a custom field:

    <?php
    ...
    namespace ...\Field;
    ...
    class NameOfFieldTypeField extends ListField

The `type` used in the field/filter XML is the class name for the field (without Field). Example:

    <form addfieldprefix="...">
    <field
      type="NameOfFieldType"

The `extends` part is entirely optional, but if you want to leverage an existing field class, then you can skip a lot
of work for getting the field to work. Mostly, we are populating fields with data from the database, and while you
_can_ do this in the model, it is cleaner and reusable across your code.

## Methods

Before getting into methods, as least the `type` property should be set to the field type (without Field):

    class NameOfFieldTypeField extends ListField {
      protected $type = "NameOfField";

Also, any custom (or customized) property should be defined for the class. For example, we have a ClawDaysList field,
which provides a list of day names (Mon, Tue, Wed, etc), but which is not always the full week, so a day filter
permits narrowing down the list of day names. Handling these custom properties occurs in the methods.

### __get(string $name): mixed|null

> Method to get certain otherwise inaccessible properties from the form field object.

In here, return any custom property values, otherwise, let the parent handle.

### __set($name, $value)

> Method to set certain otherwise inaccessible properties of the form field object.

In here, set any custom property values, otherwise, let the parent handle.

### setup(\SimpleXMLElement $element, $value, $group = null): bool

As long as you are extending an existing field type, first call parent::setup, then you can process the custom 
property. The XML values are passed in via `$this->element[]` and should be put into the class property.

    public function setup(\SimpleXMLElement $element, $value, $group = null)
    {
        $result = parent::setup($element, $value, $group);

        if ($result == true) {
            // Example
            $this->property  = $this->element['property'];
        }

        return $result;
    }

### getInput(): string

This is where the HTML generation begins. Almost certainly, override of these methods will be needed. 
`getInput` must return the HTML; a good starting point is to leverage the parent class 
(unless you are also overriding this) by getting the layout data from `$data = $this->getLayoutData()`. From here,
you can modify $data, for example, adding `<option>` tags to a list field

# Helpers References
* [Standard form field types](https://docs.joomla.org/Standard_form_field_types)
* [Joomla 4 - how to set namespace for custom field addfieldprefix](https://joomla.stackexchange.com/a/24691)