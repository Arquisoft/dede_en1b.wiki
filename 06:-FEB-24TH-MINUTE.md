## Participants
> * Cuesta Martínez, Miguel.
> * López Hernández, Sebastián.
> * Alonso Ferreiro, Luis Miguel.
> * Álvarez Díaz, Daniel.
> * González Méndez, Jesús.

## Open Isssues
> - https://github.com/Arquisoft/dede_en1b/issues/43
> - https://github.com/Arquisoft/dede_en1b/issues/44

## Review State of tasks:


## Decisions taken

> * Database access:
> > We are going to use Mongose
> * Database Schema:
> > * Product:
> > > - String Name (mandatory)
> > > - Double Price (mandatory)
> > > - String Description (mandatory)
> > > - String Image_ID (mandatory) : images will be saved in a static folder in the project.
> > > - String Catheogry (optional)
> > * User
> > > - String Name (mandatory)
> > > - String LastName (mandatory)
> > > - POD_URL (mandatory)
> > > - Password (mandatory) (cyphered) Cypher engine TBD
> > * Order
> > > - String User_ID (mandatory)
> > > - List product (mandatory)
> > > > - Product (mandatory)
> > > > - Quantity (mandatory)
> > > - Double ProductPrice
> > > - Double deliveryPrice

> * First GUI design:
> > > ![1645723874422](https://user-images.githubusercontent.com/60442261/155580200-b6abdfc6-05fa-4ec3-bdbe-64ab3c90e8a1.jpg)

> * Branches:
> > Develop branch and one branch per team member


        

