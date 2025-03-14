# Classes

deadline: cuma aksam

Task : 
    Create a class for following object with instance attribute, methods described in requirements.
    If requirements is not clear amend it.


@yusuf 
edit and merge

@berkay
- User
    # log in related instance attribute, methods
- Moderator
    // reporting related 
    
---

@anil
- Food Entry
    // nutrition info falan
- Food Catalog 
    // list of `Food Entry`s


---

@onur
```mermaid
classDiagram
    class MarketListing {
        -marketListingId String
        -foodEntryID Integer
        -price Double
        -stockQuantity Integer
        -description String
        -imageURL String
        -createdAt Date
        -lastModifiedAt Date
        
        +updateStock(quantity Integer) void
        +updatePrice(price Double) void
    }
    
    class Market {
        -marketID Integer
        -marketName String
        -marketOwnerID Integer
        -description String
        -location String
        -contact String
        -marketListings List~MarketListing~
        
        +addListing(listing MarketListing) void
        +removeListing(listingID Integer) void
        +getListingByID(listingID Integer) MarketListing
        +getListings() List~MarketListing~
    }
    
    Market "1" --> "*" MarketListing : has
```
--- 

@mete
- Recipes (find a better name)
    list of `Recipe`s
- Recipe
    // list of `Food Entry`s with amount info
    // list of `Market Listing`s
    // list of steps : list<string>

---

- Should there be `Nutrition Tips` container

---
- Meal plan
    @ arda

---

@hasancan
- Forum
    - Post #recipe
        // links
        @elma iyidir
        
---

