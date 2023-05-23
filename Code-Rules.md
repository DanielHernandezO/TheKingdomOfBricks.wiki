# Branching Workflow
![image](https://github.com/DanielHernandezO/TheKingdomOfBricks/assets/54194477/4f678446-10f3-4fbf-ab5a-057104789920)

To know more about GitHub workflow, visit this 

# General rules:

* There can't be traces of unused imports.
* The file must end with an empty newline.
* Custom files must set datatype for both params and return.

## Models:

* Must have comment showing the attributes related to the model and a short description.
* Avoid having hasFactory if the model does not have one.
* The attributes must be access through getters and setters.
* Relations functions must be defined after getters and setters.
* If the model has a validation function, must be set before getters and setters.

## Controllers:

* Must be named with suffix 'Controller'.
* The prefix of the controller will be set depending on the type of user.
* Avoid defining validations through the file.
* For all the function return types, create the import sentence.

## Views:

* Avoid creating complex logic with PHP code. Instead try to use Blade options.
* If want to use an asset (img, css, js, etc), bring it on from public folder.
* Use lang to set plain text in the view.

**NOTE:** Please run `./vendor/bin/pint` before push, at every pull request it is going to check that you did it 

