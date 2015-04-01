# How to use the DataManager class

The DataManager class allows you to write objects (Users and Products) into a file or read them from a file. To use this class, include the "DataManager.h" header into your file.

The DataManager has only one constructor which is the default one.

## Writing
To write an object into a file use the `save` methods:  
`void saveUser(const User&);`  
`void saveProduct(const Product&);`  
These methods will write the object into the end of file.

## Reading
Reading is more tricky. You can read all objects from a file with `readAll` methods:  
`List<User*> readAllUsers();`  
`List<Product*> readAllProducts();`  
Or you can read all objects that match a given predicate with `read` methods:  
`List<User*> readUsers(bool (*)(const User&));`  
`List<Product*> readProducts(bool (*)(const Product&));`  
The predicate is a function that accepts a User or a Product and returns a bool value.  
**Note**: The read functions return a list of pointers. They point to a dynamically allocated memory, so they must be deleted manually!!

## Exceptions
All methods can throw an exception of type `exception` if a file cannot be opened.

## Miscellaneous
The DataManger itself does nothing. It just calls a corresponding method of a service class (UserService or ProductService).

Users are saved into Users.txt and products are saved into Products.txt.

The `remove` methods might be added in future to support the removal of unused objects. Other methods might also be added.