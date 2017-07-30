# Dapperfy
***

### Overview
Dapperfy is a tool to generate SQL queries/commands based off of the C# object being passed in.

### Getting Started
Simply add the Dapperfy source code to your Dapper project/solution.

Add the `[PrimaryKey]` attribute to the PK value of your models.

`[PrimaryKey] ` \
`public int Id { get; set; }`

At this point, using Dapperfy is as simple as calling it when you do your Dapper queries.

`string script = Dapperfy.Add(customer);`\
`con.Open();`\
`var returnPK = con.ExecuteScalar<int>(script);`\
`return returnPK;`

