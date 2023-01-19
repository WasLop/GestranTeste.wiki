#API Providers
This project aims at a Providers CRUD with the technologies:
* C#
* .Net Core 6
* Entity framework (SQLServer)
* Swagger

The Providers can have one or more Addresses.

### Providers fields:
* **Id** (primary key)
* **Name** (This field has the Provider name)
* **CNPJ** (This field has the Provider CNPJ)
* **PhoneNumber** (This field has the Provider Phone Number)
* **EmailAddress** (This field has the Provider E-mail Address)
* **CreatedAt** (This field has the Date Time when it was created)
* **UpdatedAt** (This field contains the Date Time it was last updated)
* **IsDeleted** (When this value field is TRUE, this provider is disabled)

### Address fields:
* **Id** (primary key)
* **Country** (This field has the Country name)
* **City** (This field has the City name)
* **State** (This field has the State name)
* **StreetName** (This field has the Street name)
* **ZipCode** (This field has the ZipCode value)
* **CreatedAt** (This field has the Date Time when it was created)
* **UpdatedAt** (This field contains the Date Time it was last updated)
* **IsDeleted** (When this value field is TRUE, this Address is disabled)
* **ProviderId** (Foreign key - Relation to provider table)

# Database Diagram
![Diagrama ER de banco de dados (pé de galinha)](https://user-images.githubusercontent.com/33785194/213457064-0574d4a5-df57-47fc-9618-48cc7bfd0eac.png)

