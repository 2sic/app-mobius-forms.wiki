## Overview
To customize the form, this is what you must know

1. The form is plain old HTML with jQuery
2. The input-fields are also just plain HTML
3. The validation is plain ???
4. The (default) save command will pick up all form-fields, put the data in them in a JSON object and send it to the server
5. To ensure that the text (like "Please help me...") lands in the correct data-field on the DB, each html-node also has an _optional_ `item-property` attribute, which contains the property-name on the content-item in the DB. If this is missing, it will use the `name` or `id` attribute instead, assuming that it's the same name on the server

## Creating another field
Basically you can just duplicate an existing block with a field, and update the `item-property` as well as the `id` or `name` attribute, and you're set. 

Remember to also create the field in the **content-type** into which you will store the information. 

## Creating a Completely Different Field
This is all just HTML - just create your input-field in html as you would, and that's all you need to do. 

## Changing Required-Validation on a Field
The JS framework respects the HTML5 attribute `required`, so just change this, that's all you need to do. 

## Using Other Validations
Easy to do ...
...todo...