# ## ### API Providers
This project aims at a Providers CRUD with the technologies:
* C#
* .Net Core 6
* Entity framework (SQLServer)
* Swagger

The Providers can have one or more Addresses.

Providers fields:
* int **Id** (primary key)
* string **Name** (This field has the Provider name)
* string **CNPJ** (This field has the Provider CNPJ)
* string **PhoneNumber** (This field has the Provider Phone Number)
* string **EmailAddress** (This field has the Provider E-mail Address)
* DateTime **CreatedAt** (This field has the Date Time when it was created)
* DateTime? **UpdatedAt** (This field contains the Date Time it was last updated)
* bool **IsDeleted** (When this value field is TRUE, this provider is disabled)

Address fields:
* int **Id** (primary key)
* string **Country** (This field has the Country name)
* string **City** (This field has the City name)
* string **State** (This field has the State name)
* string **StreetName** (This field has the Street name)
* string **ZipCode** (This field has the ZipCode value)
* DateTime **CreatedAt** (This field has the Date Time when it was created)
* DateTime? **UpdatedAt** (This field contains the Date Time it was last updated)
* bool **IsDeleted** (When this value field is TRUE, this Address is disabled)
* int **ProviderId** (Foreign key - Relation to provider table)