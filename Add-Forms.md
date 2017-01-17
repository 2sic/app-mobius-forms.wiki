## Overview to Adding More Forms
Since the setup is generic, you can do anything you want. The basic setup allows you to easily add more custom forms. 

_Note that you only need to do this, if you want **multiple different forms** in this app. If you only want to customize the one form and/or re-use the same form again, this is not for you._

## Steps to Create Additional Custom Forms

1. Create another **content-type** with the fields you want to store.  
We recommand that you also add fields for `Timestamp` (date), `SenderIP` (string) and `ModuleId` (number) as this will be saved as well if the fields exist, but they are not required.
2. Create a new form file - best to copy the existing `_Contact Form.cshtml` and then [modify it as needed][cust-field].

That's all you need to do. If you want to customize even more, you can always

* copy/customize / re-program the save WebAPI (the /api/FormController.cs)
* copy/customize the JS which sends the data (the /dist/form-send.js)


[cust-field]: https://github.com/2sic/app-form-jquery-simple/wiki/Customize-Field
