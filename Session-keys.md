Session keys are set via `Helpers::sessionSet(string $key, string $value)` and retrieved via `Helper::sessionGet(string $key, (optional)string $default)`

Documented keys are:

| Key | Description |
|-----|-------------|
| referrer | Referrer that is tracked by the EB custom field 
| filter_duration | tbd |
| skillsmenuid | tbd |
| optionslink | tbd |
| eventAlias | Global site event used during registration in order to filter EB events to a particular event |
| recordid | Tracks which record is being edited in `Skillsubmission\HtmlView.php` |
| photo | Tracks photo data during record edit in `Skillsubmission\HtmlView.php` |
| eventAction | tbd |
| clawcoupon | Coupon that is tracked from RegistrationSurvey to EB checkout |
| formdata | tbd |
| menuid | tbd |
| jwt_url | tbd |
| filter_start | Tracks filtering of non-managed events (such as volunteer shifts) |
| filter_end | Tracks filtering of non-managed events (such as volunteer shifts) |
| regtype | Unused by sessionGet - delete |
