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
    @ArdaSaygan


```mermaid
classDiagram
    class MealPlan {
        -mealPlanID: Integer
        -name: String
        -userId: Integer
        -budgetAmount: float
        -budgetDuration: Frequency
        -dietarOptions: DietaryOption[]
        -meals: MealSchedule[]
        -isPublic: boolean
        -isSaved: boolean
        +MealPlan(Integer mealPlanID, String name, Integer userID, Frequency budgetDuration)
        +void addAllergy(Allergy allergy)
        +void removeAllergy(Allergy allergy)
        +void addDietaryOption(DietaryOption option)
        +void removeDietaryOption(DietaryOption option)
        +void generatePlan() 
        +status saveToCollection() 
        +void shareAsPost()
        +NutritionalSummary calculateNutritionalSummary() 
        +float calculateTotalCost() 
    }
    
    class Frequency {
        <<enumeration>>
        WEEKLY
        MONTHLY
    }
    
    class WeekDay {
        <<enumeration>>
        MONDAY
        TUESDAY
        WEDNESDAY
        THURSDAY
        FRIDAY
        SATURDAY
        SUNDAY
    }
    
    class DietaryOption {
        <<enumeration>>
        VEGAN
        VEGETARIAN
        CELIAC
    }
    
    class Allergy {
        <<enumeration>>
        PEANUT
        STRAWBERRY
        SHRIMP
    }

    class Meal {
        -mealID : Integer
        -name : String
        -recipe : Recipe
        -cost: float
        -nutritionScore : float
        +Meal(Integer mealID, String name, Recipe recipe)
        +float calculateCost()
        +float calulateNutritionScore()
    }
    
    class MealSchedule {
        -meals : Meal[]
        -days : WeekDays[]
        +MealSchedule(Meal[] meals, WeekDays[] days)
    }
    
    MealPlan "1" *-- "*" MealSchedule : contains
    MealPlan "1" o-- "*" DietaryOption : 
    MealPlan "1" o-- "many" Allergy : 
    MealPlan "1" o-- "1" Frequency : 
    
    MealSchedule "*" o-- "*" WeekDay
    MealSchedule "*" o-- "*" Meal
    
    
    Meal "*" o-- "1" Recipe : references

```

---

@hasancan
```mermaid
classDiagram
%% Forum and Post classes for Affordable & Healthy Eating Hub

class Forum {
  - posts : List~Post~
  + addPost(post : Post) : void
  + removePost(post : Post) : void
  + getPosts() : List~Post~
  + filterPostsByTag(tag : String) : List~Post~
  + sortPostsByRating() : List~Post~
}

class Post {
  - postId : int
  - content : String
  - tags : List~String~
  - postType : String "e.g., Recipe, Nutrition Tip, Meal Plan"
  - creationDate : Date
  - likes : List~int~ "User IDs who liked the post"
  - comments : List~Comment~
  - rating : double "Aggregated rating based on interactions"
  + editTags(newTags : List~String~) : void
  + like(userId : int) : void
  + unlike(userId : int) : void
  + addComment(comment : Comment) : void
  + share() : String
  + report(reason : String) : void
}

class Comment {
  - commentId : int
  - userId : int
  - content : String
  - creationDate : Date
}

Forum "1" --> "*" Post : contains
Post "1" --> "*" Comment : has
```
---

