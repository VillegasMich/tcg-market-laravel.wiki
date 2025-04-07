# Project Style Guide

## Controllers

* **Class Naming Convention**: The class should be named <object-name>Controller
* **Methods Naming Convention**: The CRUD methods should be named as follows `index()`,`show()`, `create()`, `update()`, `saveCreate()`, `saveUpdate()`, `delete()` 
* **Return types**: Every method should specify the return type.
* **Parameter types**: All the parameters in the function declarations should have the types declared.
* **View Data associative array**: Every time data needs to be sent to a view implement a `$viewData` associative array with all the information. Create `$viewData` array with all the information instantiated.
* **Keep Controller logic as simple as possible**: Don't implement extra logic inside the controllers. If other functions are needed, use a helper, util, or another type of class.
* **Error handling**: Handle errors and return the relevant information.
* **Validators**: Create a validator class inside `App/Validators` following the naming `<model>Validator.php` with a public static attribute named rules as an array. 

## Models

* **Attributes**: Define model attributes using the predefined documentation as follows: 
```php
/**
 * $this->attributes['id'] - int - contains the primary key
 * $this->attributes['name'] - string - contains the name
 * $this->orders - Order[] - contains associated orders
 */
```
* **No unnecessary setters**: Don't create setters for attributes that don't need it, for example, the id.
* **Implement the getters for Timestamps**: Always create getters for `created_at` and `updated_at`.
* **Mass assignment**: Use either the `$fillable` list for attributes that need to be filled for creation or the `$guarded` for attributes that don't need to be filled, NEVER BOTH.
* **Access using getters and setters**: Always access the attributes with the getters and setters methods.

## Views

* **Blade templates**: Use `.blade.php` for all the views, don't implement raw php brackets.
* **Access using getters and setters**: Always access the attributes with the getters and setters methods.
* **File names**: `<name>.blade.php` and the principal layout will be `app.blade.php`.
* **Use translations**: Display all the raw text using the lang function.
* **CSS**: All the CSS styling comes from TailwindCSS.
* **HTML Tabs**: Indentation for HTML files is 2.
* **Components**: Create all the components inside the Components folder, access each component with `<x-<componentName>/>`

## Routes

* **Named routes**: Always name the routes with the name from the views folder and the controller method of that route. If it is a compose name it should be like `save-create`
* **One route with one controller**: Always associate one route with a corresponding controller.
* **Use correct HTTP method**: Set the routes with the correct HTTP method, GET, POST, PUT, DELETE.
* **Keep URIs simple**: `/<model>` for default routing (index view) and so on for the rest of the controllers.
