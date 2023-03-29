# TheKingdomOfBricks
Are you a fan of Legos and would you like to have a virtual store that exclusively sells Legos? That's why The Kingdom of Bricks has arrived, the virtual Lego store where you can browse and purchase different types of Legos. This virtual store will have a user section where users can see a list of different products, purchase them individually or add them to their cart in quantities greater than one. Additionally, the virtual store will have an admin section where products can be created, modified, and deleted, and the store administrator can control the reviews that are given to the products. Both the products and the reviews can be filtered to enhance the user's experience. This virtual store will bring many benefits to the Lego community, allowing them to purchase Legos from the comfort of their own home, all on the same website.
## LOGO
![image](https://user-images.githubusercontent.com/54194477/228419952-dda8edf1-3f42-43c5-a1a4-fc3662a21f61.png)
## MODEL
A virtual Lego store was built with two types of users, administrator users and regular users. Regular users will have the ability to shop for different types of Legos, which consist of head, body, and legs, in a shopping cart. The purchase will be validated to ensure the user has sufficient funds to complete the purchase. In addition, a section for "My Purchases" will be available where users can view their purchase history. Finally, each user will have a character associated with them, which will identify them in the profile section. Administrator users will be able to manage reviews (deleting them), items (adding, deleting, and adjusting stock levels), and also have the ability to delete registered users.
## CLASS DIAGRAM
![LegoStoreTISW drawio](https://user-images.githubusercontent.com/54194477/228421205-f8f9f979-9fbf-4356-9041-be46bce01fa2.png)
## ARCHITECTURE 

## CODE RULES

**General rules:**
- There can't be traces of unused imports.
- The file must end with an empty newline.
- Custom files must set datatype for both params and return.

**Models:**
- Must have comment showing the attributes related to the model and a short description.
- Avoid having `hasFactory` if the model does not have one.
- The attributes must be access through getters and setters.
- Relations functions must be defined after getters and setters.
- If the model has a validation function, must be set before getters and setters.

**Controllers:**
- Must be named with suffix 'Controller'.
- Avoid defining validations through the file.
- For all the function return types, create the import sentence.

**Views:**
- Avoid creating complex logic with PHP code. Instead try to use Blade options.
- If want to use an asset (img, css, js, etc), bring it on from public folder.

