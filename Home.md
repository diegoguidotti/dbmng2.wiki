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

Validator example:
```js
      validator: {
        'regexp': '/^[A-Z][0-9]{3}$/', 
        'message':'Usare 1 lettere e 3 numeri (es. A123)'
      },


      validator: {
        "regexp":"/^(?:[A-Z][AEIOU][AEIOUX]|[B-DF-HJ-NP-TV-Z]{2}[A-Z]){2}(?:[\dLMNP-V]{2}(?:[A-EHLMPR-T](?:[04LQ][1-9MNP-V]|[15MR][\dLMNP-V]|[26NS][0-8LMNP-U])|[DHPS][37PT][0L]|[ACELMRT][37PT][01LM]|[AC-EHLMPR-T][26NS][9V])|(?:[02468LNQSU][048LQU]|[13579MPRTV][26NS])B[26NS][9V])(?:[A-MZ][1-9MNP-V][\dLMNP-V]{2}|[A-M][0L](?:[1-9MNP-V][\dLMNP-V]|[0L][1-9MNP-V]))[A-Z]$/i",
        "message":"Il codice fiscale inserito non è corretto"
        }
```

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

* **crud_success**: allows to attach a function that will be executed after each crud operation (insert, update, delete)
* **form_ready**: allows to attach a function that will be executed when the form will be ready.
* **table_ready**: allows to attach a function that will be executed after the table render.
* **table_success**: allows to get the raw data to perform other activities (i.e. show charts).
* **form_validation**: allows to attach a function that will be executed before submit the data.
* **prepare_cdata**: allows to attach a function that modifies the arrays before the table render (e.g. to sort by cData instead of aData).
* **crud_delete**: allows to personalize the error message to the user. If not defined the crud return the error message coming from the database 
* **crud_insert**: allows to personalize the error message to the user. If not defined the crud return the error message coming from the database 
* **crud_update**: allows to personalize the error message to the user. If not defined the crud return the error message coming from the database 

```js
    var crud = new Dbmng.Crud( ..., 
      crud_success: function(method, data){
        console.log(method,data);
      }, 
      form_ready: function(method,form){
        console.log(method,form);
      }, 
      table_ready: function(){
        // it is possible for example to hide columns
      }, 
      table_success: function(data){
        console.log(data);
        // it is possible for example to manage raw data to print/show chart
      }, 
      form_validation: function(){
        // it is possible to validate the form before submit it
      }, 
      prepare_cdata: function(cData){
        console.log(cData);
        return cData;
      }, 
      crud_delete: function(method, data){
        console.log(method,data);
        // It is possible to intercept and rewrite the error coming from the db engine 
      }, 
      crud_insert: function(method, data){
        console.log(method,data);
        // It is possible to intercept and rewrite the error coming from the db engine 
      }, 
      crud_update: function(method, data){
        console.log(method,data);
        // It is possible to intercept and rewrite the error coming from the db engine 
      }, 
   ...);
```
# external_widget
It is possible to add extra fields to the aForm fields object 

In the crud success method, before creating table it is simply to add the line like in the following example:
```js
   ...
   success: function(obj){
     obj.aForm.fields.new_field = {label: 'new field', external_widget: NewField, skip_in_form:true};
     obj.createTable({
        div_id:'#'+div_id,
     });
   }
```

Before the Crud, defining the NewField as extend of the AbstractWidget like in the example:
```js
  var NewField=Dbmng.AbstractWidget.extend({
    convert2html: function(val, data) {
      var ret = "<div>";
      ret += "foo " + data.id;
      return ret;
    },
  });

``` 