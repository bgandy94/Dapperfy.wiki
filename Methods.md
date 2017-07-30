# `FindById()`
#### `params: id (int), tableName (string), pkName (string)` 
#### `returns: a query string`

This method takes in an ID (the primary key value), the table name, and the actual name of the Primary Key as it's found in the database. After taking in these parameters, this method will return a SELECT statement that returns all of the columns in the database for that associated table where the PK of the table matches the `id` value that was passed in.

#### `usage: con.Query<Customer>(Dapperfy.FindById(id, "Customers", "Id"));`   
***
# `Getall()`- 3 overloads
## Overload 1: 
#### `params: obj (T) where T : Type`
#### `returns: a query string`
This method accepts an object of type T where T must be a Type. It takes this Type's name and assumes the associated table is the pluralized version of the type. For example, if you have a `Person` class, this method will generate a `SELECT` query from the Persons table.
#### `usage: con.Query<Customer>(Dapperfy.GetAll(typeof(Customer)));`   
## Overload 2:
#### `params: tableName (string)`
#### `returns: a query string`
This method accepts only a table name and generates a `SELECT` statement that returns all of the columns of that table and all of the rows.
#### `usage: con.Query<Customer>(Dapperfy.GetAll("Customers"));`
## Overload 3:
#### `params: tableName (string), recordCount (int)`
#### `returns: a query string`
This method accepts only a table name and generates a `SELECT` statement that returns all of the columns of that table and returns only the first number of rows specified by the `recordCount` parameter.
#### `usage: con.Query<Customer>(Dapperfy.GetAll("Customers", 1000));`

***
# `Get()`
#### `params: tableName (string), properties (params string[])`
#### `returns: a query string`
This method accepts a table name and any number of column names you'd like to select from the given table. This is helpful when you do not want to select all of the columns from the table
#### `usage: con.Query<Customer>(Dapperfy.Get("Customers", "FirstName", "LastName", "PhoneNumber"));`
***
# `Add()`- 2 overloads
## Overload 1: 
#### `params: obj (T) where T : class`
#### `returns: a inert script string`
This method accepts an object of type T where T must be a class. It takes this Type's name and assumes the associated table is the pluralized version of the type. An INSERT statement will be returned with all of the columns being inserted to that match `obj`'s properties.
**This method will skip the property of the T object that is decorated with the `PrimaryKey` attribute, so that no primary keys are added to the script. This is why it's important to add that decorator to your models**
#### `usage:`
`var testCustomer = new Customer`\
                `{`\
                    `FirstName = "test",`\
                    `LastName = "user",`\
                    `EmailAddress = "corn",`\
                    `PhoneNumber = "guy"`\
               ` };`\
                `string script = Dapperfy.Add(testCustomer);`   
