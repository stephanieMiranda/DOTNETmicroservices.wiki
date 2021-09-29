## .NET Web Api

As a reminder, .NET Web Api's use several different pieces to function.
* Controllers: This deals with routing and with the help of ASP.NET help in performing and returning various data from HTTP endpoints.
* Models: These are used to describe data accessed in the database. The models help to keep data abstracted.
* Data Transfer Object (DTOs): These also help with the abstraction of internal data from external view/access. These representations are what is sent out as opposed to the Models directly.

To connect the DTOs and the Models, instead of doing it the long way and manually connecting them, the AutoMapper package helped to simplify this process immensely! The biggest thing to keep in mind when using AutoMapper is that it's mapping from the **Source -> Target**. We create mapping profiles, and then utilize AutoMapper to create maps. To see this implementation see the source code in Profiles > PlatformsProfile.cs

## Database information

Another unique feature of this project that was new to me is the use of InMemory database creation through the use of basically a script that checks whether there's data in memory and creates it if there is none. The implementation for this is in the source code > Data > PrebDB.cs