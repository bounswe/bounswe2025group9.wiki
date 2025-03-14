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

```mermaid
classDiagram
    class FoodEntry {
        -String name
        -String category
        -float servingSize
        -float caloriesPerServing
        -float proteinContent
        -float fatContent
        -float carbohydrateContent
        -Set~String~ allergens
        -Set~String~ dietaryOptions
        -float nutritionScore
        -String imageUrl
        
        +FoodEntry(String name, String category)
        +FoodEntry(String name, String category, float servingSize, float calories, float protein, float fat, float carbs)
        +float calculateNutritionScore()
        +void updateNutritionalInfo(float calories, float protein, float fat, float carbs)
        +void updateServingSize(float servingSize)
        +void addAllergen(String allergen)
        +void removeAllergen(String allergen)
        +void addDietaryOption(String option)
        +void removeDietaryOption(String option)
        +boolean isDietCompatible(String dietType)
        +Set~String~ getAllCompatibleDiets()
        +boolean isAllergenFree(String allergen)
        +boolean isAllergenFree(Set~String~ allergens)
        +Map~String, Object~ getFullDetails()
    }
    
    class FoodCatalog {
        -List~FoodEntry~ foodItems
        -Map categorizedItems
        
        +void addFoodItem(FoodEntry item)
        +void removeFoodItem(FoodEntry item)
        +List~FoodEntry~ searchByName(String nameQuery)
        +List~FoodEntry~ filterByNutritionScore(float minScore)
        +List~FoodEntry~ filterByDietaryOption(String option)
        +List~FoodEntry~ filterByAllergenFree(Set~String~ allergens)
        +List~FoodEntry~ filterByCategory(String category)
        +FoodEntry getFoodItemById(String id)
        +List~FoodEntry~ getAllFoodItems()
    }
    
    FoodCatalog "1" o-- "many" FoodEntry : contains >
```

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
## Recipe Related Class Diagrams
```mermaid
classDiagram
    class RecipeList {
        -recipes: List<Recipe>
        +RecipeList()
        +void addRecipe(Recipe recipe)
        +void removeRecipe(Integer recipeID)
        +Recipe? findRecipe(String name)
        +void listAllRecipes()
    }
    class Recipe {
        -recipeID: Integer
        -name: String
        -ingredients: List<String>
        -instructions: String
        -prepTime: int
        -cookTime: int
        -totalTime: int
        +Recipe(Integer recipeID, String name, List<String> ingredients, String instructions, int prepTime, int cookTime)
        +int calculateTotalTime()
        +void displayRecipe()
    }

    

    RecipeList "1" *-- "*" Recipe: contains

```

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

