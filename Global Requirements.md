# Global Requirements

## Functional Requirements
* Perform validation on the page or dialog when the user submits the form or when the user initiates an action, not when they exit the field.
* Invalid fields should be highlighted with a red border when they fail validation. Fields should return to their original border color when valid.
* A validation summary should be displayed at the bottom of the page with a bulleted list of validation errors in red text.  Scroll to the validation summary to be visible to the user.
* All text inputs should have a maximum length. The length should be derived from the associated database field. If there is no database field and no length is defined then please ask what it should be.
* If a text input is associated with an integer it should only allow numbers. Perform range validation.  The minimum and maximum value should come from the associated database field.  If there is no database field and no range is defined then please ask what it should be.
* Use a masked edit field for currency (decimal) with two decimal places.
* Use a masked edit field for phone numbers with a format of (999) 999-9999.
* Use a masked edit field for zip code.  Allow a 5 digit postal code and the zip + 4.
* Use a regular expression to validate email, url, and credit card numbers.

### Consistent Validation Messages
Please follow these guidelines for validation messages.
| Field                   | Validation Type           | Value                                                       | Message                                                                            |
|-------------------------|---------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------|
| Phone Number            | Required Field Validation |                                                             | Phone Number is required.                                                          |
| Social Security Number  | Format Validation         | 288-                                                        | Please enter a valid Social Security Number. It is in an invalid format.           |
| Siblings                | Range Validation          | 100                                                         | Siblings must be between 0 and 20.                                                 |
| Minimum Password Length | Compare Validation        | Minimum Password Length: 25 <br>Maximum Password Length: 20 | Minimum Password Length must be less than or equal to the Maximum Password Length. |


## Non Functional Requirements
* Applications, Web Pages and Dialogs should load in less than a second. 
* Any operation initiated by a user should finish in less than a second.
* Any API operation should finish in less than a second.  If it exceeds that threshold try these things in this order:
    * Add indexes to the database but only for string, integer, or GUID fields.
    * Implement paging.
    * Implement caching. Invalidate the cache for the table for an add, update, or delete. Also invalidate the any cache combined views that use the table.
    * Optimize the database query.
