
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

What seems to work is to `json_encode` the resulting array value. I haven't tracked how the json gets decoded during load.

For checkboxes, `json_encode` did not work, but an `implode` by commas, did. More to track down as well.