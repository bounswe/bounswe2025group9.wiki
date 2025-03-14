## Market Listing Related Class Diagrams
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
        +getListingByID(listingID Integer): MarketListing
        +getListings() List~MarketListing~
    }
    
    Market "1" --> "*" MarketListing : has

```
## Food Related Class Diagrams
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