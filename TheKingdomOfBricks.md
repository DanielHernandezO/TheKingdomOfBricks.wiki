# TheKingdomOfBricks
Are you a fan of Legos and would you like to have a virtual store that exclusively sells Legos? That's why The Kingdom of Bricks has arrived, the virtual Lego store where you can browse and purchase different types of Legos. This virtual store will have a user section where users can see a list of different products, purchase them individually or add them to their cart in quantities greater than one. Additionally, the virtual store will have an admin section where products can be created, modified, and deleted, and the store administrator can control the reviews that are given to the products. Both the products and the reviews can be filtered to enhance the user's experience. This virtual store will bring many benefits to the Lego community, allowing them to purchase Legos from the comfort of their own home, all on the same website.
## LOGO
![image](https://user-images.githubusercontent.com/54194477/228419952-dda8edf1-3f42-43c5-a1a4-fc3662a21f61.png)
## MODEL
A virtual Lego store was built with two types of users, administrator users and regular users. Regular users will have the ability to shop for different types of Legos, which consist of head, body, and legs, in a shopping cart. The purchase will be validated to ensure the user has sufficient funds to complete the purchase. In addition, a section for "My Purchases" will be available where users can view their purchase history. Finally, each user will have a character associated with them, which will identify them in the profile section. Administrator users will be able to manage reviews (deleting them), items (adding, deleting, and adjusting stock levels), and also have the ability to delete registered users.
## CLASS DIAGRAM
![LegoStoreTISW drawio](https://user-images.githubusercontent.com/54194477/228421205-f8f9f979-9fbf-4356-9041-be46bce01fa2.png)
## ARCHITECTURE 
![Architecture drawio](https://user-images.githubusercontent.com/54194477/228426690-c43354a0-51b5-44e5-b3d0-102d327e0a69.png)
## WORKFLOW
![WhatsApp Image 2023-03-17 at 11 19 58 PM](https://user-images.githubusercontent.com/54194477/228426768-32d0ba01-7d28-478c-80a6-6eb7b8b50ea2.jpeg)

To work in this project everyone must folloe gitflow, here is a description:
Gitflow is a branching model for Git version control system that provides a clear and structured approach to managing code changes and releases in a software development project. The Gitflow model defines a specific workflow that includes different branches, their purposes, and when they should be used.

At a high level, Gitflow consists of two primary branches: master and develop. The master branch is used to store the stable, production-ready code, while the develop branch is used as the main branch for development.

In addition to the primary branches, Gitflow defines several other types of branches, including feature branches, release branches, and hotfix branches.

Feature branches are used for implementing new features or making significant changes to the codebase. These branches are created off of the develop branch and merged back into it once the changes are complete.

Release branches are used for preparing the codebase for a new release. These branches are created off of the develop branch when a release is imminent and are used for bug fixes and other minor changes.

Hotfix branches are used for fixing critical issues in the production code. These branches are created off of the master branch and are merged back into both the master and develop branches once the fix is complete.

Overall, Gitflow is designed to provide a consistent and organized approach to managing the software development process, enabling teams to collaborate effectively, minimize conflicts, and maintain a stable codebase.

Before merge the changes into another branch your changes need to be check by some checkers in the continuous integration, they check if there is another PR of the same branch and close it and if the project works well. An finally, your changes need to be approved by the architect or another person of the team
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
- The prefix of the controller will be set depending on the type of user.
- Avoid defining validations through the file.
- For all the function return types, create the import sentence.

**Views:**
- Avoid creating complex logic with PHP code. Instead try to use Blade options.
- If want to use an asset (img, css, js, etc), bring it on from public folder.
- Use lang to set plain text in the view.

NOTE: Please run ./vendor/bin/pint before push
