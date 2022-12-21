
# Notes

Example field:

    <field
        name="sponsors"
        type="list"
        label="Sponsors"
        description="Select sponsors"
        multiple="true"
        layout="joomla.form.field.list-fancy-select"
        default=""
        required="false"
    />

_Note: This field's selection values are set in the model `getForm` method._
`See: /layouts/joomla/form/field/list-fancy-select.php`

What seems to work is to `json_encode` the resulting array value with the model's `AdminModel\save()` implementation prior to calling the parent save(). I haven't tracked how the json gets decoded during load.

For checkboxes, `json_encode` did not work, but an `implode` by commas, did. More to track down as well.