Welcome to the dbmng2 wiki!

# Field attributes:
* **label**: Label of the field (mandatory)
* **type**:  varchar, date, int (mandatory)
* **widget**: type of widgets:
  * _select_: dropdown selection
  * _password_: Password input
  * _hidden_: Hidden input (to store field that cannot be edited (e.g. keys, filters etc...))
  * _checkbox_: checkbox selection
* **readonly**: true/false editable field
* **nullable**: true/false required field
* **validator**: to be used to validate some specific field. Allowed value: email, url, ip.
* **voc_val**: if the select widget is selected define the key/value options

For some widget some attribute must be defined:
* **AutocompleteWidget**:
  * _url_: the api url
  * _autocomplete_fieldname_: the name of the field that should be showed
  * _autocomplete_key_: the key field that the system use to store the data in the db
  * _not_found_ (optional): message to be showed if no item are available
* **DateWidget**:
  * _date_format_view_: (optional, needs jQueryUI) the date format that will be used in the field visualization (default dd-mm-yy)
* **FileWidget**:
  * _url_: the api url
  * _path_file_: the path where the file will be uploaded
  * _class_: the class for the button
  * _add_icon_: the icon for the add button
  * _remove_icon_: the icon for the remove button
  * _label_file_: the label for the button
  * _uploading_text_: the text that will be showed during the file upload
  * _mime_types_: allow to define the file the the widget accept - default: images, text, pdf
  * _size_bytes_: allow to define the max dimension the widget accept - default: 20 Mb
* **SelectNM Widget**:
  * _out_type_: allow to define the widget output: select (default value) or checkbox
  * _table_nm_: the table NM
  * _field_nm_: the field NM
  * _search_nm_: allow to add a text input before the items to search and filter it (available only if out_type=checkbox)
  * _search_nm_placeholder_: allow to assign a placeholder to text input

# aParam (js)

* **search**: an object with key/value parameters to filter the search (e.g. search: {'sex':'F'} filters only records where sex='F')
* **user_function**: array ({inline:1, upd:1, del:1, ins:1})
  * **inline** true/false : enable inline editing button
  * **upd** true/false : enable update button
  * **del** true/false : enable delete button
  * **ins** true/false : enable insert button
  * **custom_user_function**: a function(data, method); if return true disable the button for that specific data and method (insert, update, delete, custom_function name)
* **ui**: 
  * btn_edit {label:'Edit', class: 'btn-success', icon: 'fa fa-pencil'},
  * btn_edit_inline
  * btn_delete {label:'Delete', icon:'fa fa-trash', confirm_message: '<_your_message_>'}
  * btn_save
  * table_class
* **hide_label**: true/false
* **hide_placeholder**: true/false (default false, can hide pkaceholder if the label is hidden)
* **template_form**: an optional way to define an html text to be used as form input/update template. insert in any element of the form a data-content attributes with the name of the field. DBMNG2 will append to the container the widget form. Ex. a <div data-content='author'></div> will contain the widget of the "author" field

# Crud (js) options

* **crud_success**: allow to attach a function that will be executed after each crud operation (insert, update, delete)
* **form_ready**: allow to attach a function that will be executed when the form will be ready.
* **table_ready**: allow to attach a function that will be executed after the table render.
* **form_validation**: allow to attach a function that will be executed before submit the data.
* **prepare_cdata**: allow to attach a function that modifies the arrays before the table render (e.g. to sort by cData instead of aData).
```js
    var crud = new Dbmng.Crud( ..., 
      crud_success: function(method, data){
        console.log(method);
        console.log(data);
      }, 
      form_ready: function(method,form){
        console.log(method);
        console.log(form);
      }, 
      table_ready: function(){
        // it is possible for example to hide columns
      }, 
      form_validation: function(){
        // it is possible to validate the form before submit it
      }, 
      prepare_cdata: function(cData){
        console.log(cData);
        return cData;
      }, 
   ...);
```
