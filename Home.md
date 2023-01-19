# ## ### API Providers
This project aims at a Providers CRUD with the technologies:
* C#
* .Net Core 6
* Entity framework (SQLServer)
* Swagger

The Providers can have one or more Addresses.
Providers filds:
* int Id
* string Name
* string CNPJ
* string PhoneNumber
* string EmailAddress
* DateTime CreatedAt
* DateTime? UpdatedAt
* bool IsDeleted

Address filds:
public int Id { get; set; }
string Country { get; set; }
string City { get; set; }
string State { get; set; }
string StreetName { get; set; }
string ZipCode { get; set; }DateTime CreatedAt { get; set; }
        DateTime? UpdatedAt { get; set; }
        bool IsDeleted { get; set; }
        int ProviderId { get; set; }