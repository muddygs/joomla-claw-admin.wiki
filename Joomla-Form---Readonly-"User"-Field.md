The Joomla [User Standard Field](https://docs.joomla.org/User_form_field_type) does not provide full support for readonly. While the code (located at `layouts/joomla/form/field/user.php` as of Joomla 4.3) does have a readonly handler, it does not populate hidden fields to handle resubmission of the form properly.

Our usage scenario is that once a user account is selected for a presenter, it cannot be changed. In the front end, this is handled in the controller by using the `getIdentity` method from `Factory::getApplication()`. In the back end, we might be creating a presenter manually, so one needs the ability to select the user account to associate with that user.

To work around this, we create 3 fields in the form XML:

```
  <field
    name="uid"
    type="user"
    label="Account"
    required="true"
    readonly="false"
  />
  <field
    name="uid_readonly_name"
    label="Account"
    type="text"
    readonly="true"
    default="0"
  />
  <field
    name="uid_readonly_uid"
    type="hidden"
    default="0"
  />
```

We then have code to decide which fields to display and to handle pushing `uid_readonly_uid` into `uid` for validation when in readonly mode.

## Setting up for readonly

* If the record id is 0:
  * Use the `user` field
* If the record id is not 0:
  * Use the two readonly fields

This is handled in the HtmlView.php and edit.php codes:

[HtmlView.php](../blob/main/component/admin/src/View/Presenter/HtmlView.php):
```
$field = $this->form->getField('uid');
$this->form->uid = 0;

if ( $field->value ) {
	$this->form->uid = $field->value;
	$user = new User($this->form->uid);
	$name = $user->name;

	$field = $this->form->getField('uid_readonly_name');
	$this->form->setFieldAttribute($field->getAttribute('name'), 'default', $name);
	$field = $this->form->getField('uid_readonly_uid');
	$this->form->setFieldAttribute($field->getAttribute('name'), 'default', $this->form->uid);
}
```

[edit.php](../blob/main/component/admin/tmpl/presenter/edit.php):

`edit.php`:
```
<?php if (($this->form->uid ?? 0) == 0):
	echo $this->form->renderField('uid');
else:
	echo $this->form->renderField('uid_readonly_name');
	echo $this->form->renderField('uid_readonly_uid');
endif; ?>
```
## Loading the form data
Upon first load, we will get the data from the database, per normal operations. However, if we already have data AND if the uid data is from the readonly fields, we need to shunt that into uid in `loadFormData()`:

[PresenterModel.php](../blob/main/component/admin/src/Model/PresenterModel.php):

```
    if (empty($data))
    {
      $data = $this->getItem();
    } else {
      // Handle readonly account data 
      if ( !array_key_exists('uid', $data) && $data['uid_readonly_uid'] ?? 0 != 0) {
        $data['uid'] = $data['uid_readonly_uid'];
      }
    }
```

## Submission handling
Finally, we shunt the uid_readonly_uid into uid with a custom validate(). If validation fails, `$data['uid']` will be set and similar to loading the record upon first edit, or will continue to save():

[PresenterModel.php](../blob/main/component/admin/src/Model/PresenterModel.php):

```
  public function validate($form, $data, $group = null)
  {
    // Handle readonly account data 
    if ( $data['uid_readonly_uid'] != 0 ) $data['uid'] = $data['uid_readonly_uid'];

    return parent::validate($form, $data, $group);
  }
```
