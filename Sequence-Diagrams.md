# Sequence Diagrams
## Template
```mermaid
sequenceDiagram
    actor Client
    Client->>Object1: request(data)
    activate Object1
    
    Object1->>Object2: processData(data)
    activate Object2
    Object2->>Database: query(data)
    activate Database
    Database-->>Object2: result
    deactivate Database
    Object2-->>Object1: processedResult
    deactivate Object2
    
    alt success
        Object1-->>Client: response(result)
    else error
        Object1-->>Client: errorResponse(error)
        deactivate Object1
    end

```

## Use Case 1: Food Database
### Browse Food Items
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant FoodController
    participant FoodService
    participant FoodRepository
    participant Database
    
    %% Browse Food Items
    User->>Frontend: Browse Food Catalog
    activate Frontend
    Frontend->>FoodController: getFoodItems(filters)
    activate FoodController
    FoodController->>FoodService: retrieveFoodItems(filters)
    activate FoodService
    FoodService->>FoodRepository: findByFilters(filters)
    activate FoodRepository
    FoodRepository->>Database: query(filters)
    activate Database
    Database-->>FoodRepository: foodItemsData
    deactivate Database
    FoodRepository-->>FoodService: foodEntities
    deactivate FoodRepository
    
    %% Include stored base prices (1.1.5.1)
    FoodService->>FoodService: enrichWithBasePrices(foodEntities)
    Note over FoodService: Each food includes:<br/>- Base Price<br/>- Price Category ($, $$, $$$)<br/>- price_unit metadata
    
    FoodService-->>FoodController: foodItemDTOs
    deactivate FoodService
    FoodController-->>Frontend: foodItemsResponse
    deactivate FoodController
    Frontend-->>User: Display Food Items with Prices
    deactivate Frontend
```
### Propose New Food Item
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant FoodController
    participant FoodService
    participant FoodRepository
    participant Database  
    
    %% Propose New Food Item
    User->>Frontend: Submit New Food Item Form
    activate Frontend
    Note over User,Frontend: Mandatory: Name, Category, Macros<br/>Optional: Micronutrients, Base Price, Serving Size
    Frontend->>FoodController: proposeNewFoodItem(foodItemData)
    activate FoodController
    FoodController->>FoodService: proposeFoodItem(foodItemData)
    activate FoodService
    FoodService->>FoodService: validateFoodData(foodItemData)
    
    alt invalid data
        FoodService-->>FoodController: validationError
        FoodController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Errors
    else valid data
        %% Calculate nutrition score per 1.1.3
        FoodService->>FoodService: calculateNutritionScore(foodItemData)
        Note over FoodService: Score = 0.30*ProteinZ + 0.30*CarbQuality<br/>+ 0.40*NutrientBalance (0.00-10.00)
        
        %% Validate price if provided (1.1.9.1, 1.1.9.2)
        alt Base Price provided
            FoodService->>FoodService: validatePriceSubmission(basePrice, currency, priceUnit)
            Note over FoodService: Price pending moderator validation
        end
        
        FoodService->>FoodRepository: save(newFoodItem, status="PENDING")
        activate FoodRepository
        FoodRepository->>Database: insert(newFoodItem)
        activate Database
        Database-->>FoodRepository: success
        deactivate Database
        FoodRepository-->>FoodService: savedFoodItem
        deactivate FoodRepository
        FoodService-->>FoodController: proposalSubmittedDTO
        deactivate FoodService
        FoodController-->>Frontend: successResponse
        deactivate FoodController
        Frontend-->>User: Display Success Message<br/>(Awaiting Moderator Approval)
        deactivate Frontend
    end
```
### View Food Item Details
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant FoodController
    participant FoodService
    participant UserService
    participant FoodRepository
    participant Database
    
    %% View Food Item Details with Micronutrients (1.1.7, 1.1.8)
    User->>Frontend: Select Food Item
    activate Frontend
    Frontend->>FoodController: getFoodItemDetails(itemId, userId)
    activate FoodController
    FoodController->>FoodService: retrieveFoodItemDetails(itemId, userId)
    activate FoodService
    FoodService->>FoodRepository: findById(itemId)
    activate FoodRepository
    FoodRepository->>Database: query(itemId)
    activate Database
    Database-->>FoodRepository: foodItemData
    deactivate Database
    FoodRepository-->>FoodService: foodEntity
    deactivate FoodRepository
    
    alt item not found
        FoodService-->>FoodController: itemNotFoundError
        FoodController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    else item found
        %% Get user's nutrition profile for tailored DV (1.1.7.3, 1.2.17)
        alt userId provided
            FoodService->>UserService: getNutritionProfile(userId)
            activate UserService
            UserService->>Database: query(userId, nutritionProfile)
            activate Database
            Database-->>UserService: profileData
            deactivate Database
            
            alt user has nutrition profile
                UserService-->>FoodService: userProfileDTO
                Note over UserService,FoodService: Includes: age range, sex,<br/>pregnancy/lactation status
                FoodService->>FoodService: calculateTailoredDV(profileData)
            else no nutrition profile
                UserService-->>FoodService: noProfile
                FoodService->>FoodService: useGeneralAdultDV()
            end
            deactivate UserService
        else no userId
            FoodService->>FoodService: useGeneralAdultDV()
        end
        
        %% Prepare micronutrient display (1.1.7)
        FoodService->>FoodService: prepareMicronutrientData(foodEntity, dailyValues)
        Note over FoodService: For each micronutrient:<br/>- Calculate coverage % vs DV (capped at 100%)<br/>- Prepare help tooltip (1.1.7.3)
        
        %% Prepare per 100g and per serving views (1.1.7.1, 1.1.8)
        alt foodEntity has serving size
            FoodService->>FoodService: calculatePerServingNutrition(foodEntity)
            Note over FoodService: Scale all macro/micro values<br/>to serving size (1.1.8.2)
        end
        
        %% Include nutrition score formula reference per 1.1.3
        FoodService->>FoodService: attachScoreReference(foodEntity)
        Note over FoodService: Include formula, data source,<br/>last update date
        
        FoodService-->>FoodController: foodItemDetailDTO
        Note over FoodService,FoodController: Includes:<br/>- Macros (per 100g & per serving)<br/>- Micros with DV % (per 100g & per serving)<br/>- Help tooltips (tailored if profile exists)<br/>- Toggle capability<br/>- Base Price & Price Category<br/>- Score with formula reference
        deactivate FoodService
        FoodController-->>Frontend: foodItemDetailsResponse
        deactivate FoodController
        Frontend-->>User: Display Food Item Details
        Note over Frontend,User: Shows:<br/>- Toggle: per 100g ⟷ per serving<br/>- Micronutrients with DV % and tooltips<br/>- Price & Score with references
        deactivate Frontend
    end
```
### Filter Food Items By Dietary Options
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant FoodController
    participant FoodService
    participant FoodRepository
    participant Database

    %% Filter Food Items By Dietary Options
    User->>Frontend: Select Dietary Filter(s)
    activate Frontend
    Note over User,Frontend: Options: Low-fat, High-protein,<br/>Vegetarian, Vegan, Celiac-friendly,<br/>Gluten-free, Lactose-free (1.1.4)
    Frontend->>FoodController: filterFoodItems(dietaryOptions)
    activate FoodController
    FoodController->>FoodService: filterByDietaryOptions(dietaryOptions)
    activate FoodService
    FoodService->>FoodRepository: findByDietaryOptions(dietaryOptions)
    activate FoodRepository
    FoodRepository->>Database: query(dietaryOptions)
    activate Database
    Database-->>FoodRepository: filteredData
    deactivate Database
    FoodRepository-->>FoodService: filteredEntities
    deactivate FoodRepository
    FoodService-->>FoodController: filteredFoodItemDTOs
    deactivate FoodService
    FoodController-->>Frontend: filteredFoodItemsResponse
    deactivate FoodController
    Frontend-->>User: Display Filtered Food Items
    deactivate Frontend
```

### Compare Food Items
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant FoodController
    participant FoodService
    participant FoodRepository
    participant Database
    
    %% Compare Food Items (1.1.6)
    User->>Frontend: Select Foods to Compare
    activate Frontend
    Note over User,Frontend: User selects 2-5 food items
    Frontend->>FoodController: compareFoodItems(foodItemIds, comparisonBasis)
    activate FoodController
    Note over Frontend,FoodController: comparisonBasis: "per_100g" or "per_serving"
    
    FoodController->>FoodService: retrieveComparisonData(foodItemIds, comparisonBasis)
    activate FoodService
    
    %% Get food item details
    loop For each food item
        FoodService->>FoodRepository: findById(foodItemId)
        activate FoodRepository
        FoodRepository->>Database: query(foodItemId)
        activate Database
        Database-->>FoodRepository: foodItemData
        deactivate Database
        FoodRepository-->>FoodService: foodEntity
        deactivate FoodRepository
    end
    
    %% Normalize data based on comparison basis (1.1.6.2)
    FoodService->>FoodService: normalizeNutritionData(foodEntities, comparisonBasis)
    Note over FoodService: If "per_serving": scale all values<br/>to serving size for each food
    
    %% Prepare spider/radar chart data (1.1.6.1)
    FoodService->>FoodService: prepareRadarChartData(normalizedData)
    Note over FoodService: At least 5 axes:<br/>- Protein density<br/>- Fiber<br/>- Iron<br/>- Vitamin C<br/>- Saturated fat (inverse)
    
    FoodService-->>FoodController: comparisonDataDTO
    Note over FoodService,FoodController: Includes: radar chart data,<br/>side-by-side nutrition tables,<br/>price comparison, legend
    deactivate FoodService
    
    FoodController-->>Frontend: comparisonResponse
    deactivate FoodController
    Frontend-->>User: Display Interactive Comparison
    Note over Frontend,User: Shows: spider/radar chart,<br/>toggle for per 100g/per serving,<br/>detailed nutrition tables
    deactivate Frontend
```

### Set/Update Base Price (Moderator)
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant FoodService
    participant PriceService
    participant FoodRepository
    participant Database
    
    %% Set/Update Base Price (1.1.5, 1.8.17, 1.1.9)
    Moderator->>Frontend: Set/Update Price for Food Item
    activate Frontend
    Note over Moderator,Frontend: During approval or price update
    Frontend->>ModeratorController: setFoodPrice(itemId, basePrice, priceUnit, servingSize)
    activate ModeratorController
    Note over Frontend,ModeratorController: priceUnit: "per_100g" (default) or "per_unit"<br/>servingSize: optional
    
    ModeratorController->>FoodService: updateFoodPriceAndServing(itemId, basePrice, priceUnit, servingSize)
    activate FoodService
    
    %% Validate price data (1.1.9.2)
    FoodService->>FoodService: validatePriceData(basePrice, priceUnit, currency)
    Note over FoodService: Validate: basePrice > 0,<br/>priceUnit valid, currency specified
    
    alt invalid price data
        FoodService-->>ModeratorController: validationError
        ModeratorController-->>Frontend: errorResponse
        Frontend-->>Moderator: Display Validation Error
    else valid price data
        %% Update food item with price (1.1.5.1)
        FoodService->>FoodRepository: updatePrice(itemId, basePrice, priceUnit, currency)
        activate FoodRepository
        FoodRepository->>Database: update(itemId, basePrice, priceUnit, currency)
        activate Database
        Database-->>FoodRepository: success
        deactivate Database
        FoodRepository-->>FoodService: priceUpdated
        deactivate FoodRepository
        
        %% Update serving size if provided (1.1.8.1)
        alt servingSize provided
            FoodService->>FoodRepository: updateServingSize(itemId, servingSize)
            activate FoodRepository
            FoodRepository->>Database: update(itemId, servingSize, servingLabel)
            activate Database
            Note over FoodRepository,Database: Store: serving amount (g),<br/>label (e.g., "1 slice (30g)")
            Database-->>FoodRepository: success
            deactivate Database
            FoodRepository-->>FoodService: servingSizeUpdated
            deactivate FoodRepository
        end
        
        %% Auto-assign price category (1.1.5.3)
        FoodService->>PriceService: calculatePriceCategory(itemId, basePrice, priceUnit)
        activate PriceService
        PriceService->>Database: getTertiles(priceUnit)
        activate Database
        Note over PriceService,Database: Get tertiles for foods with<br/>same price_unit
        Database-->>PriceService: tertileData
        deactivate Database
        PriceService->>PriceService: assignCategory(basePrice, tertileData)
        Note over PriceService: Assign: $ (lowest), $$ (middle),<br/>$$$ (highest) based on tertiles
        PriceService->>Database: update(itemId, priceCategory)
        activate Database
        Database-->>PriceService: success
        deactivate Database
        PriceService-->>FoodService: categoryAssigned
        deactivate PriceService
        
        %% Audit log (1.1.5.5)
        FoodService->>Database: logPriceChange(itemId, moderatorId, oldPrice, newPrice, timestamp)
        activate Database
        Note over Database: Log: actor, old/new values,<br/>timestamp, reason
        Database-->>FoodService: logged
        deactivate Database
        
        FoodService-->>ModeratorController: priceSetDTO
        deactivate FoodService
        ModeratorController-->>Frontend: successResponse
        deactivate ModeratorController
        Frontend-->>Moderator: Display Price Set Confirmation
        Note over Frontend,Moderator: Shows: Base Price, Price Category,<br/>Serving Size (if set)
        deactivate Frontend
    end
```

### Recalculate Price Categories
```mermaid
sequenceDiagram
    participant Scheduler
    participant PriceService
    participant FoodRepository
    participant Database
    
    %% Automated Price Category Recalculation (1.1.5.3)
    Scheduler->>PriceService: triggerPriceCategoryRecalculation()
    activate PriceService
    Note over Scheduler,PriceService: Runs weekly or when ≥50 prices change
    
    %% Process each price_unit group separately
    PriceService->>Database: getPriceUnitGroups()
    activate Database
    Database-->>PriceService: priceUnitList
    deactivate Database
    
    loop For each price_unit
        PriceService->>FoodRepository: getAllFoodsByPriceUnit(priceUnit)
        activate FoodRepository
        FoodRepository->>Database: query(priceUnit, orderBy=basePrice ASC)
        activate Database
        Database-->>FoodRepository: foodItemsWithPrices
        deactivate Database
        FoodRepository-->>PriceService: foodList
        deactivate FoodRepository
        
        %% Calculate tertiles within this price_unit group (1.1.5.3)
        PriceService->>PriceService: calculateTertiles(foodList)
        Note over PriceService: Divide into 3 equal groups:<br/>Lowest 33% = $<br/>Middle 34% = $$<br/>Highest 33% = $$$
        
        %% Update categories for each food
        loop For each food in group
            alt category changed AND not manually overridden
                PriceService->>Database: update(foodId, priceCategory)
                activate Database
                Note over PriceService,Database: Only update if no manual override<br/>exists (1.1.5.4)
                Database-->>PriceService: updated
                deactivate Database
            end
        end
    end
    
    PriceService->>Database: logRecalculation(timestamp, itemsUpdated)
    activate Database
    Database-->>PriceService: logged
    deactivate Database
    
    PriceService-->>Scheduler: recalculationComplete
    deactivate PriceService
```



## Use Case 2: User Profile Management
### View Profile
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant ImpactService
    participant ModerationService
    participant UserRepository
    participant Database
    
    %% View Profile
    User->>Frontend: Request Profile View
    activate Frontend
    Frontend->>UserController: getProfile(userId)
    activate UserController
    UserController->>UserService: getUserProfile(userId)
    activate UserService
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    %% Get impact metrics (1.2.14)
    UserService->>ImpactService: getImpactMetrics(userId)
    activate ImpactService
    ImpactService->>Database: queryMetrics(userId)
    activate Database
    Note over ImpactService,Database: Get: total recipes, posts,<br/>likes, shares, helped count
    Database-->>ImpactService: metricsData
    deactivate Database
    ImpactService->>ImpactService: calculateImpactSummaryBadge(metricsData)
    Note over ImpactService: Badge based on contribution level (1.2.16)
    ImpactService-->>UserService: impactMetricsDTO
    deactivate ImpactService
    
    %% Get moderation history (1.2.12)
    UserService->>ModerationService: getUserModerationHistory(userId)
    activate ModerationService
    ModerationService->>Database: queryModerationActions(userId)
    activate Database
    Note over ModerationService,Database: Get: warnings, post removals,<br/>bans, suspensions with reasons
    Database-->>ModerationService: moderationHistory
    deactivate Database
    ModerationService-->>UserService: moderationHistoryDTO
    deactivate ModerationService
    
    UserService-->>UserController: userProfileDTO
    Note over UserService,UserController: Includes: basic info, profile photo,<br/>impact metrics, badges, moderation history
    deactivate UserService
    UserController-->>Frontend: userProfileResponse
    deactivate UserController
    Frontend-->>User: Display Profile with Impact Metrics
    deactivate Frontend
```
### View Other User's Profile 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant ImpactService
    participant RecipeService
    participant PostService
    participant UserRepository
    participant Database
    
    User->>Frontend: Click on Username/Profile Photo
    activate Frontend
    Frontend->>UserController: getPublicProfile(targetUserId, viewerUserId)
    activate UserController
    UserController->>UserService: retrievePublicProfile(targetUserId, viewerUserId)
    activate UserService
    
    UserService->>UserRepository: findById(targetUserId)
    activate UserRepository
    UserRepository->>Database: query(targetUserId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    %% Check privacy settings (2.4.2)
    UserService->>UserService: filterOptionalFields(userEntity)
    Note over UserService: Hide optional fields per user privacy:<br/>Home address, City, Postal Code
    
    %% Get public content
    UserService->>RecipeService: getUserPublicRecipes(targetUserId)
    activate RecipeService
    RecipeService-->>UserService: publicRecipesDTO
    deactivate RecipeService
    
    UserService->>PostService: getUserPublicPosts(targetUserId)
    activate PostService
    PostService-->>UserService: publicPostsDTO
    deactivate PostService
    
    %% Get impact metrics (1.2.14) if visible (2.4.14)
    UserService->>ImpactService: getVisibleImpactMetrics(targetUserId)
    activate ImpactService
    ImpactService->>Database: queryMetrics(targetUserId)
    activate Database
    Database-->>ImpactService: metricsData
    deactivate Database
    ImpactService->>ImpactService: applyVisibilitySettings(metricsData)
    Note over ImpactService: Respect user's Show/Hide settings (2.4.14)
    ImpactService-->>UserService: visibleMetricsDTO
    deactivate ImpactService
    
    UserService-->>UserController: publicProfileDTO
    Note over UserService,UserController: Includes: profession tags, visible recipes,<br/>posts, badges, visible impact metrics
    deactivate UserService
    UserController-->>Frontend: publicProfileResponse
    deactivate UserController
    Frontend-->>User: Display Public Profile
    deactivate Frontend
```
### Update Contact Information
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant UserRepository
    participant Database
    
    %% Update Contact Information
    User->>Frontend: Submit Updated Contact Info
    activate Frontend
    Note over User,Frontend: Optional fields: Home address,<br/>City, Postal Code (2.4.2)
    Frontend->>UserController: updateContactInfo(userId, contactInfo)
    activate UserController
    UserController->>UserService: updateUserContact(userId, contactInfo)
    activate UserService
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    UserService->>UserService: validateContactInfo(contactInfo)
    UserService->>UserRepository: save(updatedUser)
    activate UserRepository
    UserRepository->>Database: update(updatedUser)
    activate Database
    Database-->>UserRepository: success
    deactivate Database
    UserRepository-->>UserService: updatedEntity
    deactivate UserRepository
    UserService-->>UserController: updatedProfileDTO
    deactivate UserService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend-->>User: Display Updated Profile
    deactivate Frontend
```
### Manage Allergens
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant UserRepository
    participant Database
    
    %% Manage Allergens
    User->>Frontend: Select/Deselect Allergen or Add Custom
    activate Frontend
    Note over User,Frontend: Predefined: Gluten, lactose, peanuts, soy,<br/>shellfish, eggs, tree nuts, sesame, fish,<br/>sulfites, artificial colorants, preservatives (1.2.1)
    Frontend->>UserController: updateAllergens(userId, allergensList)
    activate UserController
    UserController->>UserService: updateUserAllergens(userId, allergensList)
    activate UserService
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    %% Validate custom allergens (1.2.2)
    UserService->>UserService: validateAllergens(allergensList)
    Note over UserService: Validate predefined allergens<br/>and sanitize custom entries
    
    UserService->>UserService: updateAllergens(userEntity, allergensList)
    UserService->>UserRepository: save(updatedUser)
    activate UserRepository
    UserRepository->>Database: update(updatedUser)
    activate Database
    Database-->>UserRepository: success
    deactivate Database
    UserRepository-->>UserService: updatedEntity
    deactivate UserRepository
    UserService-->>UserController: updatedAllergensDTO
    deactivate UserService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend-->>User: Display Updated Allergens
    deactivate Frontend
```
### Upload/Update Profile Photo
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant FileService
    participant UserService
    participant UserRepository
    participant FileStorage
    participant Database
    
    User->>Frontend: Upload Profile Photo
    activate Frontend
    Note over User,Frontend: Max 5MB, formats: JPEG, PNG (1.2.5.a, 1.2.5.b)
    Frontend->>Frontend: validateFileSize()
    
    alt file > 5MB
        Frontend-->>User: Display Size Error
    else valid file
        Frontend->>UserController: uploadProfilePhoto(userId, photoFile)
        activate UserController
        UserController->>FileService: validateAndProcessImage(photoFile)
        activate FileService
        
        FileService->>FileService: validateFormat(photoFile)
        Note over FileService: Check JPEG/PNG format
        FileService->>FileService: optimizeImage(photoFile)
        Note over FileService: Resize/compress if needed
        
        FileService->>FileStorage: saveFile(photoFile)
        activate FileStorage
        FileStorage-->>FileService: fileUrl
        deactivate FileStorage
        
        FileService-->>UserController: processedPhotoDTO
        deactivate FileService
        
        UserController->>UserService: updateProfilePhoto(userId, fileUrl)
        activate UserService
        UserService->>UserRepository: findById(userId)
        activate UserRepository
        UserRepository->>Database: query(userId)
        activate Database
        Database-->>UserRepository: userData
        deactivate Database
        UserRepository-->>UserService: userEntity
        deactivate UserRepository
        
        %% Delete old photo if exists
        alt userEntity.profilePhotoUrl exists
            UserService->>FileStorage: deleteFile(oldPhotoUrl)
            activate FileStorage
            FileStorage-->>UserService: deleted
            deactivate FileStorage
        end
        
        UserService->>UserService: updatePhotoUrl(userEntity, fileUrl)
        UserService->>UserRepository: save(updatedUser)
        activate UserRepository
        UserRepository->>Database: update(updatedUser)
        activate Database
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: updatedEntity
        deactivate UserRepository
        
        UserService-->>UserController: photoUpdatedDTO
        deactivate UserService
        UserController-->>Frontend: successResponse
        deactivate UserController
        Frontend-->>User: Display Updated Profile Photo
        deactivate Frontend
    end
```
### Remove Profile Photo 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant UserRepository
    participant FileStorage
    participant Database
    
    User->>Frontend: Remove Profile Photo
    activate Frontend
    Frontend->>UserController: removeProfilePhoto(userId)
    activate UserController
    UserController->>UserService: deleteProfilePhoto(userId)
    activate UserService
    
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    alt profilePhotoUrl exists
        UserService->>FileStorage: deleteFile(profilePhotoUrl)
        FileStorage-->>UserService: deleted
        
        UserService->>UserService: setDefaultAvatar(userEntity)
        Note over UserService: Set to default avatar (1.2.5.c)
        
        UserService->>UserRepository: save(updatedUser)
        activate UserRepository
        UserRepository->>Database: update(updatedUser)
        activate Database
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: updatedEntity
        deactivate UserRepository
        
        UserService-->>UserController: photoRemovedDTO
        UserController-->>Frontend: successResponse
        Frontend-->>User: Display Default Avatar
        
    else no photo exists
        UserService-->>UserController: noPhotoError
        UserController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    end
    
    deactivate UserService
    deactivate UserController
    deactivate Frontend
```
### Manage Profession Tags
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant FileService
    participant UserRepository
    participant FileStorage
    participant Database
    
    User->>Frontend: Add Profession Tag (e.g., Dietitian)
    activate Frontend
    Frontend->>UserController: addProfessionTag(userId, tagType, certificate)
    activate UserController
    UserController->>UserService: addUserProfessionTag(userId, tagType, certificate)
    activate UserService
    
    %% Upload certificate (1.2.10)
    UserService->>FileService: uploadCertificate(userId, certificate)
    activate FileService
    FileService->>FileService: validateCertificateFile()
    FileService->>FileStorage: saveFile(certificate)
    activate FileStorage
    FileStorage-->>FileService: certificateUrl
    deactivate FileStorage
    FileService-->>UserService: certificateDTO
    deactivate FileService
    
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    %% Add tag with "Unverified" badge (1.2.9)
    UserService->>UserService: addProfessionTag(userEntity, tagType, certificateUrl)
    Note over UserService: Tag marked as "Unverified"<br/>until moderator approval (1.8.5)
    
    UserService->>UserRepository: save(updatedUser)
    activate UserRepository
    UserRepository->>Database: update(updatedUser)
    activate Database
    Database-->>UserRepository: success
    deactivate Database
    UserRepository-->>UserService: updatedEntity
    deactivate UserRepository
    
    UserService-->>UserController: professionTagAddedDTO
    deactivate UserService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend-->>User: Display Tag with "Unverified" Badge
    Note over Frontend,User: Tag will show as verified<br/>after moderator approval
    deactivate Frontend
```
### Report User
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant ReportService
    participant UserService
    participant Database
    
    User->>Frontend: Report User
    activate Frontend
    Note over User,Frontend: Reasons:<br/>a) Invalid certificate<br/>b) Misleading information
    Frontend->>UserController: reportUser(reporterId, reportedUserId, reason, description)
    activate UserController
    UserController->>ReportService: createUserReport(reporterId, reportedUserId, reason, description)
    activate ReportService
    
    ReportService->>ReportService: validateReportReason(reason)
    Note over ReportService: Validate against allowed reasons (1.2.11)
    
    alt invalid reason
        ReportService-->>UserController: validationError
        UserController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    else valid reason
        ReportService->>UserService: getUserDetails(reportedUserId)
        activate UserService
        UserService-->>ReportService: userDetailsDTO
        deactivate UserService
        
        ReportService->>Database: saveReport(reportData)
        activate Database
        Database-->>ReportService: success
        deactivate Database
        
        ReportService->>ReportService: notifyModerators(reportData)
        Note over ReportService: Alert moderators for review (1.8.6)
        
        ReportService-->>UserController: reportCreatedDTO
        deactivate ReportService
        UserController-->>Frontend: successResponse
        deactivate UserController
        Frontend-->>User: Display Report Confirmation
        deactivate Frontend
    end
```
### View Moderation History 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant ModerationService
    participant Database
    
    User->>Frontend: View Account Status/Moderation History
    activate Frontend
    Frontend->>UserController: getModerationHistory(userId)
    activate UserController
    UserController->>ModerationService: retrieveUserModerationHistory(userId)
    activate ModerationService
    
    ModerationService->>Database: queryModerationActions(userId)
    activate Database
    Note over ModerationService,Database: Get all moderation actions:<br/>- Warnings with reasons<br/>- Post removals with reasons<br/>- Bans/suspensions with reasons<br/>- Timestamps for each action
    Database-->>ModerationService: moderationRecords
    deactivate Database
    
    ModerationService->>ModerationService: formatHistoryForDisplay(moderationRecords)
    Note over ModerationService: Group by type, sort by date,<br/>include detailed reasons
    
    ModerationService-->>UserController: moderationHistoryDTO
    deactivate ModerationService
    UserController-->>Frontend: historyResponse
    deactivate UserController
    Frontend-->>User: Display Moderation History
    Note over Frontend,User: Shows: action type, reason,<br/>date, moderator ID, appeal status
    deactivate Frontend
```
### Toggle Impact Metrics Visibility
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant ImpactService
    participant UserRepository
    participant Database
    
    User->>Frontend: Toggle Impact Metric Visibility
    activate Frontend
    Note over User,Frontend: Can toggle Show/Hide for:<br/>- Total recipes<br/>- Total posts<br/>- Total likes<br/>- Total shares<br/>- Helped count
    Frontend->>UserController: updateMetricVisibility(userId, metricType, isVisible)
    activate UserController
    UserController->>ImpactService: setMetricVisibility(userId, metricType, isVisible)
    activate ImpactService
    
    ImpactService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>ImpactService: userEntity
    deactivate UserRepository
    
    ImpactService->>ImpactService: updateVisibilitySettings(userEntity, metricType, isVisible)
    Note over ImpactService: Update user preferences for metric visibility (2.4.14)
    
    ImpactService->>UserRepository: save(updatedUser)
    activate UserRepository
    UserRepository->>Database: update(updatedUser)
    activate Database
    Database-->>UserRepository: success
    deactivate Database
    UserRepository-->>ImpactService: updatedEntity
    deactivate UserRepository
    
    ImpactService-->>UserController: visibilityUpdatedDTO
    deactivate ImpactService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend-->>User: Display Updated Visibility Settings
    deactivate Frontend
```
### View Personal Contributions Dashboard 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant ImpactService
    participant BadgeService
    participant Database
    
    User->>Frontend: View Contributions Dashboard
    activate Frontend
    Frontend->>UserController: getContributionsDashboard(userId)
    activate UserController
    UserController->>ImpactService: retrieveContributionsData(userId)
    activate ImpactService
    
    %% Get impact metrics (1.2.14)
    ImpactService->>Database: queryImpactMetrics(userId)
    activate Database
    Note over ImpactService,Database: Get metrics updated ≤60s:<br/>- Total recipes<br/>- Total posts<br/>- Total likes received<br/>- Total shares<br/>- Helped count for meal plans
    Database-->>ImpactService: metricsData
    deactivate Database
    
    %% Calculate badges (1.2.19)
    ImpactService->>BadgeService: calculateBadges(metricsData)
    activate BadgeService
    BadgeService->>BadgeService: evaluateBadgeCriteria(metricsData)
    Note over BadgeService: Determine badges based on:<br/>- Recipe shares milestone<br/>- Helpful posts count<br/>- Community engagement level
    BadgeService-->>ImpactService: earnedBadges
    deactivate BadgeService
    
    %% Get Impact Summary Badge (1.2.16)
    ImpactService->>ImpactService: generateImpactSummaryBadge(metricsData)
    Note over ImpactService: Summary badge showing<br/>overall contribution level
    
    ImpactService-->>UserController: contributionsDashboardDTO
    deactivate ImpactService
    UserController-->>Frontend: dashboardResponse
    deactivate UserController
    Frontend-->>User: Display Contributions with Badges
    Note over Frontend,User: Shows metrics, badges,<br/>and recognition for positive actions (1.2.13)
    deactivate Frontend
```
### Set Optional Nutrition Profile
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant UserRepository
    participant Database
    
    User->>Frontend: Update Nutrition Profile (Optional)
    activate Frontend
    Note over User,Frontend: Optional fields (1.2.17):<br/>- Age range<br/>- Sex<br/>- Pregnancy/lactation status
    Frontend->>UserController: updateNutritionProfile(userId, profileData)
    activate UserController
    
    UserController->>UserService: setNutritionProfile(userId, profileData)
    activate UserService
    
    UserService->>UserService: validateProfileData(profileData)
    Note over UserService: Validate: age range valid,<br/>sex in allowed values,<br/>pregnancy/lactation boolean
    
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    UserService->>UserService: updateNutritionProfileFields(userEntity, profileData)
    Note over UserService: All fields remain private by default (2.4, 1.2.17.a)
    
    UserService->>UserRepository: save(updatedUser)
    activate UserRepository
    UserRepository->>Database: update(userId, nutritionProfile, privacySettings)
    activate Database
    Note over UserRepository,Database: Store with privacy flag:<br/>private=true (default per 1.2.17.a)
    Database-->>UserRepository: success
    deactivate Database
    UserRepository-->>UserService: updated
    deactivate UserRepository
    
    UserService-->>UserController: profileUpdatedDTO
    deactivate UserService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend-->>User: Display Update Confirmation
    Note over Frontend,User: "Profile updated. This will tailor<br/>micronutrient Daily Values for you."
    deactivate Frontend
```

### Follow/Unfollow
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant ImpactService
    participant UserRepository
    participant Database
    
    User->>Frontend: Follow/Unfollow Another User
    activate Frontend
    Frontend->>UserController: toggleFollow(userId, targetUserId)
    activate UserController
    UserController->>UserService: toggleUserFollow(userId, targetUserId)
    activate UserService
    
    UserService->>UserRepository: checkFollowStatus(userId, targetUserId)
    activate UserRepository
    UserRepository->>Database: query(userId, targetUserId, followRelationship)
    activate Database
    Database-->>UserRepository: followStatus
    deactivate Database
    UserRepository-->>UserService: isFollowing
    deactivate UserRepository
    
    alt isFollowing = true
        %% Unfollow
        UserService->>UserRepository: removeFollow(userId, targetUserId)
        activate UserRepository
        UserRepository->>Database: delete(followRelationship)
        activate Database
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: unfollowed
        deactivate UserRepository
        
        %% Update counts (1.2.18.b)
        UserService->>ImpactService: updateFollowCounts(userId, targetUserId)
        activate ImpactService
        ImpactService->>Database: decrementFollowingCount(userId)
        activate Database
        Database-->>ImpactService: updated
        deactivate Database
        ImpactService->>Database: decrementFollowerCount(targetUserId)
        activate Database
        Database-->>ImpactService: updated
        deactivate Database
        ImpactService-->>UserService: countsUpdated
        deactivate ImpactService
        
        UserService-->>UserController: unfollowedDTO
    else isFollowing = false
        %% Follow
        UserService->>UserRepository: addFollow(userId, targetUserId)
        activate UserRepository
        UserRepository->>Database: insert(followRelationship, timestamp)
        activate Database
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: followed
        deactivate UserRepository
        
        %% Update counts (1.2.18.b)
        UserService->>ImpactService: updateFollowCounts(userId, targetUserId)
        activate ImpactService
        ImpactService->>Database: incrementFollowingCount(userId)
        activate Database
        Database-->>ImpactService: updated
        deactivate Database
        ImpactService->>Database: incrementFollowerCount(targetUserId)
        activate Database
        Database-->>ImpactService: updated
        deactivate Database
        ImpactService-->>UserService: countsUpdated
        deactivate ImpactService
        
        UserService-->>UserController: followedDTO
    end
    
    deactivate UserService
    UserController-->>Frontend: successResponse
    deactivate UserController
    Frontend->>Frontend: updateFollowButton()
    Frontend-->>User: Display Updated Follow Status
    Note over Frontend,User: Button text changes:<br/>Follow ⟷ Unfollow
    deactivate Frontend
```
### View Following/Followers List
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant UserService
    participant UserRepository
    participant Database
    
    User->>Frontend: View Following/Followers
    activate Frontend
    Note over User,Frontend: From profile page (1.2.18.a)
    Frontend->>UserController: getFollowLists(userId, listType)
    activate UserController
    Note over Frontend,UserController: listType: "following" or "followers"
    
    UserController->>UserService: retrieveFollowList(userId, listType)
    activate UserService
    
    alt listType = "following"
        UserService->>UserRepository: getUsersFollowedBy(userId)
        activate UserRepository
        UserRepository->>Database: query(followRelationships WHERE followerId=userId)
        activate Database
        Database-->>UserRepository: followedUsersData
        deactivate Database
        UserRepository-->>UserService: followedUsers
        deactivate UserRepository
        
    else listType = "followers"
        UserService->>UserRepository: getUsersFollowing(userId)
        activate UserRepository
        UserRepository->>Database: query(followRelationships WHERE followedId=userId)
        activate Database
        Database-->>UserRepository: followersData
        deactivate Database
        UserRepository-->>UserService: followerUsers
        deactivate UserRepository
    end
    
    UserService->>UserService: formatUserList(users)
    Note over UserService: Include: username, profile photo,<br/>profession tags, badges
    
    UserService-->>UserController: followListDTO
    deactivate UserService
    UserController-->>Frontend: followListResponse
    deactivate UserController
    Frontend-->>User: Display Following/Followers List
    Note over Frontend,User: Shows list with:<br/>- User profiles<br/>- Follow/Unfollow buttons<br/>- Follower/Following counts
    deactivate Frontend
```

## Use Case 3: Recipe Management 
### Create a Recipe
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant RecipeService
    participant FoodService
    participant RecipeRepository
    participant Database
    
    %% Create a Recipe
    User->>Frontend: Submit Recipe Form
    activate Frontend
    Note over User,Frontend: Includes: ingredients with units,<br/>preparation steps, optional store recommendations
    Frontend->>RecipeController: createRecipe(userId, recipeData)
    activate RecipeController
    RecipeController->>RecipeService: createNewRecipe(userId, recipeData)
    activate RecipeService
    RecipeService->>RecipeService: validateRecipeData(recipeData)
    
    alt invalid data
        RecipeService-->>RecipeController: validationError
        RecipeController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Errors
    else valid data
        %% Get ingredient details and link to food items (1.3.2)
        RecipeService->>FoodService: getIngredientsDetails(ingredientIds)
        activate FoodService
        FoodService-->>RecipeService: ingredientsDetails
        Note over FoodService,RecipeService: Each ingredient references<br/>its food item with Base Price (1.3.4)
        deactivate FoodService
        
        %% Calculate nutrition score (1.3.7)
        RecipeService->>RecipeService: calculateNutritionScore(ingredientsDetails)
        Note over RecipeService: Aggregate score based on:<br/>ingredient quality, macronutrient balance,<br/>micronutrient density
        
        %% Calculate recipe cost using Base Prices (1.3.5, note after 1.3.6)
        RecipeService->>RecipeService: estimateRecipeCost(ingredientsDetails, quantities)
        Note over RecipeService: Sum ingredient costs from Base Price<br/>using quantity and price_unit<br/>Derive budget hint from Price Categories
        
        %% Save recipe
        RecipeService->>RecipeRepository: save(newRecipe)
        activate RecipeRepository
        RecipeRepository->>Database: insert(newRecipe)
        activate Database
        Note over RecipeRepository,Database: Store: ingredients list, steps,<br/>nutrition score, total cost,<br/>per-ingredient costs, budget hint
        Database-->>RecipeRepository: success
        deactivate Database
        RecipeRepository-->>RecipeService: savedRecipe
        deactivate RecipeRepository
        
        RecipeService-->>RecipeController: recipeCreatedDTO
        deactivate RecipeService
        RecipeController-->>Frontend: successResponse
        deactivate RecipeController
        Frontend-->>User: Display Success & New Recipe
        Note over Frontend,User: Shows: recipe details, nutrition score,<br/>cost breakdown, ingredient links, budget hint
        deactivate Frontend
    end
```
### View Recipe Details
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant RecipeService
    participant FoodService
    participant RecipeRepository
    participant Database
    
    %% View Recipe Details
    User->>Frontend: Select Recipe
    activate Frontend
    Frontend->>RecipeController: getRecipeDetails(recipeId)
    activate RecipeController
    RecipeController->>RecipeService: retrieveRecipeDetails(recipeId)
    activate RecipeService
    RecipeService->>RecipeRepository: findById(recipeId)
    activate RecipeRepository
    RecipeRepository->>Database: query(recipeId)
    activate Database
    Database-->>RecipeRepository: recipeData
    deactivate Database
    RecipeRepository-->>RecipeService: recipeEntity
    deactivate RecipeRepository
    
    alt recipe not found
        RecipeService-->>RecipeController: recipeNotFoundError
        RecipeController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    else recipe found
        %% Get ingredient details with nutritional links (1.3.2)
        RecipeService->>FoodService: getIngredientsDetails(recipeEntity.ingredientIds)
        activate FoodService
        FoodService-->>RecipeService: ingredientsDetails
        Note over FoodService,RecipeService: Each ingredient includes:<br/>- Link to food item<br/>- Nutritional values<br/>- Current Base Price
        deactivate FoodService
        
        %% Recalculate cost with current Base Prices (1.3.5)
        RecipeService->>RecipeService: recalculateRecipeCost(ingredientsDetails, quantities)
        Note over RecipeService: Use stored Base Price from each<br/>food item (1.1.5.1)<br/>Display per-ingredient & total costs (1.3.5)
        
        RecipeService-->>RecipeController: recipeDetailsDTO
        deactivate RecipeService
        RecipeController-->>Frontend: recipeDetailsResponse
        deactivate RecipeController
        Frontend-->>User: Display Recipe Details
        Note over Frontend,User: Shows: ingredients with nutritional links,<br/>steps, nutrition score, cost breakdown, budget hint
        deactivate Frontend
    end
    
```
### Filter and Sort Recipes
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant RecipeService
    participant RecipeRepository
    participant Database
    
    %% Filter and Sort Recipes
    User->>Frontend: Select Recipe Filters/Sorting
    activate Frontend
    Note over User,Frontend: Sorting options (1.3.6, 1.3.8):<br/>a) Lowest to highest cost<br/>b) Highest to lowest cost<br/>c) Best cost-to-nutrition ratio<br/>d) Highest to lowest nutrition score<br/>e) Minimum nutrition threshold<br/>f) Ranking<br/>g) Newest to oldest
    Frontend->>RecipeController: getRecipes(filters, sorting)
    activate RecipeController
    RecipeController->>RecipeService: retrieveRecipes(filters, sorting)
    activate RecipeService
    RecipeService->>RecipeRepository: findByFilters(filters, sorting)
    activate RecipeRepository
    RecipeRepository->>Database: query(filters, sorting)
    activate Database
    Database-->>RecipeRepository: recipesData
    deactivate Database
    RecipeRepository-->>RecipeService: recipeEntities
    deactivate RecipeRepository
    
    alt cost-based sorting requested (1.3.6.a, 1.3.6.b, 1.3.6.c)
        %% Calculate costs using stored Base Prices
        RecipeService->>RecipeService: calculateRecipeCosts(recipeEntities)
        Note over RecipeService: Sum ingredient Base Prices<br/>for each recipe (1.3.5)
        
        alt best cost-to-nutrition ratio (1.3.6.c)
            RecipeService->>RecipeService: calculateCostToNutritionRatio(costs, nutritionScores)
            Note over RecipeService: Ratio = cost / nutrition score
            RecipeService->>RecipeService: sortByCostToNutritionRatio(recipeEntities)
        else lowest to highest cost (1.3.6.a)
            RecipeService->>RecipeService: sortByLowestCost(recipeEntities, costData)
        else highest to lowest cost (1.3.6.b)
            RecipeService->>RecipeService: sortByHighestCost(recipeEntities, costData)
        end
        
    else nutrition-based sorting (1.3.8.a, 1.3.8.b, 1.3.8.c)
        alt highest to lowest nutrition score (1.3.8.a)
            RecipeService->>RecipeService: sortByNutritionScore(recipeEntities, "DESC")
        else minimum nutrition threshold (1.3.8.b)
            RecipeService->>RecipeService: filterByMinNutritionScore(recipeEntities, threshold)
        else overall nutrition score (1.3.8.c)
            Note over RecipeService: Already included in recipe data
        end
        
    else other sorting options (1.3.8.d, 1.3.8.e)
        alt ranking (1.3.8.d)
            RecipeService->>RecipeService: sortByRanking(recipeEntities)
            Note over RecipeService: Sort by user ratings/likes
        else newest to oldest (1.3.8.e)
            RecipeService->>RecipeService: sortByPostingDate(recipeEntities, "DESC")
        end
    end
    
    RecipeService-->>RecipeController: recipeDTOs
    deactivate RecipeService
    RecipeController-->>Frontend: recipesResponse
    deactivate RecipeController
    Frontend-->>User: Display Filtered/Sorted Recipes
    Note over Frontend,User: Shows recipes with:<br/>costs, nutrition scores, dates
    deactivate Frontend
```
### Update Recipe Cost 
```mermaid
sequenceDiagram
    participant Scheduler
    participant RecipeService
    participant RecipeRepository
    participant Database
    
    %% Automated Recipe Cost Update (triggered after Base Price updates)
    Scheduler->>RecipeService: triggerRecipeCostUpdate()
    activate RecipeService
    Note over Scheduler,RecipeService: Runs after moderator updates Base Prices
    
    RecipeService->>RecipeRepository: getAllActiveRecipes()
    activate RecipeRepository
    RecipeRepository->>Database: query(status="PUBLISHED")
    activate Database
    Database-->>RecipeRepository: recipesList
    deactivate Database
    RecipeRepository-->>RecipeService: recipeEntities
    deactivate RecipeRepository
    
    loop For each recipe
        RecipeService->>RecipeService: extractIngredientIds(recipe)
        
        %% Get current Base Prices (1.3.4, 1.3.5)
        RecipeService->>Database: getIngredientBasePrices(ingredientIds)
        activate Database
        Note over RecipeService,Database: Get stored Base Price<br/>for each ingredient (1.1.5.1)
        Database-->>RecipeService: currentBasePrices
        deactivate Database
        
        RecipeService->>RecipeService: recalculateTotalCost(currentBasePrices, quantities)
        Note over RecipeService: Sum of ingredient costs using<br/>Base Price × quantity (1.3.5)
        
        alt cost changed
            RecipeService->>RecipeRepository: updateRecipeCost(recipeId, newCost)
            activate RecipeRepository
            RecipeRepository->>Database: update(recipeId, totalCost, perIngredientCosts)
            activate Database
            Note over RecipeRepository,Database: Update both total and<br/>per-ingredient costs (1.3.5)
            Database-->>RecipeRepository: success
            deactivate Database
            RecipeRepository-->>RecipeService: updated
            deactivate RecipeRepository
        end
    end
    
    RecipeService->>RecipeService: logUpdateSummary()
    Note over RecipeService: Record: recipes updated,<br/>timestamp
    
    RecipeService-->>Scheduler: updateComplete
    deactivate RecipeService
```
### View Recipe Nutrition Analysis
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant RecipeService
    participant FoodService
    participant Database
    
    User->>Frontend: View Nutrition Analysis
    activate Frontend
    Frontend->>RecipeController: getRecipeNutritionAnalysis(recipeId)
    activate RecipeController
    RecipeController->>RecipeService: retrieveNutritionAnalysis(recipeId)
    activate RecipeService
    
    RecipeService->>RecipeService: getRecipeById(recipeId)
    Note over RecipeService: Get recipe with ingredient list
    
    %% Get detailed nutrition for each ingredient (1.3.2)
    RecipeService->>FoodService: getIngredientsNutrition(ingredientIds, quantities)
    activate FoodService
    
    loop For each ingredient
        FoodService->>Database: queryFoodItemNutrition(ingredientId)
        activate Database
        Note over FoodService,Database: Get: macronutrients, micronutrients,<br/>nutrition score
        Database-->>FoodService: nutritionData
        deactivate Database
        FoodService->>FoodService: scaleByQuantity(nutritionData, quantity)
    end
    
    FoodService-->>RecipeService: aggregatedNutrition
    deactivate FoodService
    
    %% Calculate recipe nutrition score (1.3.7)
    RecipeService->>RecipeService: calculateRecipeNutritionScore(aggregatedNutrition)
    Note over RecipeService: Based on:<br/>- Ingredient quality<br/>- Macronutrient balance<br/>- Micronutrient density
    
    RecipeService->>RecipeService: formatNutritionAnalysis(aggregatedNutrition, score)
    Note over RecipeService: Include:<br/>- Total macros (protein, carbs, fat)<br/>- Key micronutrients<br/>- Overall nutrition score<br/>- Per-serving breakdown
    
    RecipeService-->>RecipeController: nutritionAnalysisDTO
    deactivate RecipeService
    RecipeController-->>Frontend: nutritionAnalysisResponse
    deactivate RecipeController
    Frontend-->>User: Display Detailed Nutrition Analysis
    Note over Frontend,User: Shows: macros, micros, score,<br/>per-serving data, links to food items
    deactivate Frontend
```
### Link Recipe Ingredients to Food Items 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant RecipeService
    participant FoodService
    participant Database
    
    User->>Frontend: Add Ingredient to Recipe
    activate Frontend
    Note over User,Frontend: User types ingredient name<br/>or searches food database
    Frontend->>RecipeController: searchFoodItems(searchTerm)
    activate RecipeController
    RecipeController->>FoodService: searchFoodDatabase(searchTerm)
    activate FoodService
    
    FoodService->>Database: queryFoodItems(searchTerm)
    activate Database
    Database-->>FoodService: matchingFoodItems
    deactivate Database
    
    FoodService-->>RecipeController: foodItemsDTO
    deactivate FoodService
    RecipeController-->>Frontend: searchResults
    deactivate RecipeController
    
    Frontend-->>User: Display Food Items with Nutrition Info
    Note over Frontend,User: Each result shows:<br/>- Food name<br/>- Nutrition score<br/>- Current price<br/>- Link to full nutrition details
    deactivate Frontend
    
    User->>Frontend: Select Food Item & Specify Quantity
    activate Frontend
    Frontend->>Frontend: addIngredientToRecipe(foodItemId, quantity, unit)
    Note over Frontend: Store reference to food item (1.3.2)<br/>Include quantity and unit
    Frontend-->>User: Show Ingredient Added with Link
    Note over Frontend,User: Ingredient displays as link<br/>to food item nutritional values
    deactivate Frontend
```
### View Ingredient Nutritional Link
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant RecipeController
    participant FoodService
    participant PriceService
    participant Database
    
    User->>Frontend: Click Ingredient Link in Recipe
    activate Frontend
    Note over User,Frontend: User clicks linked ingredient<br/>to view full nutrition details
    Frontend->>RecipeController: getIngredientNutrition(foodItemId, quantity)
    activate RecipeController
    RecipeController->>FoodService: retrieveFoodItemWithScaling(foodItemId, quantity)
    activate FoodService
    
    FoodService->>Database: queryFoodItem(foodItemId)
    activate Database
    Database-->>FoodService: foodItemData
    deactivate Database
    
    %% Get current price (1.3.4)
    FoodService->>PriceService: getCurrentPrice(foodItemId)
    activate PriceService
    PriceService-->>FoodService: priceData
    deactivate PriceService
    
    %% Scale nutrition to recipe quantity
    FoodService->>FoodService: scaleNutritionToQuantity(foodItemData, quantity)
    Note over FoodService: Calculate nutrition values<br/>based on recipe quantity
    
    FoodService-->>RecipeController: scaledFoodItemDTO
    deactivate FoodService
    RecipeController-->>Frontend: ingredientNutritionResponse
    deactivate RecipeController
    
    Frontend-->>User: Display Modal/Page with Full Nutrition Info
    Note over Frontend,User: Shows:<br/>- Scaled nutritional values<br/>- Nutrition score with formula reference<br/>- Current price<br/>- Dietary classifications<br/>- Allergen warnings
    deactivate Frontend
```
## Use Case 4: Forum & Nutrition Tips
### Create a Forum Post
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ModerationService
    participant PostRepository
    participant Database
    
    User->>Frontend: Submit Post Form
    activate Frontend
    Note over User,Frontend: Post types: Dietary tip,<br/>Recipe, Meal plan (1.4.7)
    
    Frontend->>Frontend: showCompliancePrompt()
    Frontend-->>User: Display Compliance Acknowledgment
    Note over Frontend,User: "I acknowledge that the content<br/>is compliant with community rules"
    
    User->>Frontend: Accept & Submit
    Frontend->>ForumController: createPost(userId, postData)
    activate ForumController
    ForumController->>PostService: createNewPost(userId, postData)
    activate PostService
    PostService->>PostService: validatePostData(postData)
    
    alt invalid data
        PostService-->>ForumController: validationError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Errors
    else valid data
        PostService->>ModerationService: detectHarmfulContent(postData.content)
        ModerationService->>ModerationService: runSentimentAnalysis(content)
        Note over ModerationService: Check for: harassment, spamming,<br/>exclusionary behavior, misinformation
        
        alt harmful content detected
            ModerationService-->>PostService: harmfulContentDetected(reason)
            PostService->>PostService: flagPost(postData, reason)
            PostService-->>ForumController: postFlaggedDTO
            ForumController-->>Frontend: flaggedResponse(reason)
            Frontend-->>User: Display Flag Notice & Appeal Option
            Note over Frontend,User: Shows: reason for flag,<br/>appeal process link (1.8.12)
            
        else content approved
            ModerationService-->>PostService: contentApproved
            PostService->>PostRepository: save(newPost)
            activate PostRepository
            PostRepository->>Database: insert(newPost)
            activate Database
            Database-->>PostRepository: success
            deactivate Database
            PostRepository-->>PostService: savedPost
            deactivate PostRepository
            PostService-->>ForumController: postCreatedDTO
            ForumController-->>Frontend: successResponse
            Frontend-->>User: Display Success & New Post
        end
    end
    
    deactivate PostService
    deactivate ForumController
    deactivate Frontend
```
### Create Anonymous Post
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ModerationService
    participant PostRepository
    participant Database
    
    User->>Frontend: Submit Post with Anonymous Option
    activate Frontend
    Note over User,Frontend: User enables "Post Anonymously"<br/>checkbox (1.4.15, 2.4.1)
    
    %% Compliance acknowledgment (1.4.14)
    Frontend->>Frontend: showCompliancePrompt()
    Frontend-->>User: Display Compliance Acknowledgment
    
    User->>Frontend: Accept & Submit
    Frontend->>ForumController: createPost(userId, postData, isAnonymous=true)
    activate ForumController
    ForumController->>PostService: createNewPost(userId, postData, isAnonymous=true)
    activate PostService
    PostService->>PostService: validatePostData(postData)
    
    %% Automated detection (1.8.10)
    PostService->>ModerationService: detectHarmfulContent(postData.content)
    activate ModerationService
    ModerationService-->>PostService: contentApproved
    deactivate ModerationService
    
    %% Create anonymous post
    PostService->>PostService: maskAuthorIdentity(userId, postData)
    Note over PostService: Store userId internally<br/>but hide from public display
    
    PostService->>PostRepository: save(newAnonymousPost)
    activate PostRepository
    PostRepository->>Database: insert(post, displayAuthor="Anonymous")
    activate Database
    Note over PostRepository,Database: Store actual userId for moderation<br/>but mark as anonymous for display
    Database-->>PostRepository: success
    deactivate Database
    PostRepository-->>PostService: savedPost
    deactivate PostRepository
    
    PostService-->>ForumController: postCreatedDTO
    deactivate PostService
    ForumController-->>Frontend: successResponse
    deactivate ForumController
    Frontend-->>User: Display Success (Posted as Anonymous)
    Note over Frontend,User: Post shows "Anonymous"<br/>instead of username
    deactivate Frontend
```
### Edit Post Tags
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant PostRepository
    participant Database
    
    %% Edit Post Tags
    User->>Frontend: Update Post Tags
    activate Frontend
    Note over User,Frontend: Tags: Dietary tip, Recipe,<br/>Meal plan (1.4.1, 1.4.7)
    Frontend->>ForumController: updatePostTags(postId, newTags)
    activate ForumController
    ForumController->>PostService: updateTags(postId, newTags)
    activate PostService
    PostService->>PostRepository: findById(postId)
    activate PostRepository
    PostRepository->>Database: query(postId)
    activate Database
    Database-->>PostRepository: postData
    deactivate Database
    PostRepository-->>PostService: postEntity
    deactivate PostRepository
    
    alt user not owner
        PostService-->>ForumController: unauthorizedError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    else user is owner
        PostService->>PostService: validateTags(newTags)
        PostService->>PostRepository: save(updatedPost)
        activate PostRepository
        PostRepository->>Database: update(updatedPost)
        activate Database
        Database-->>PostRepository: success
        deactivate Database
        PostRepository-->>PostService: updatedPost
        deactivate PostRepository
        PostService-->>ForumController: tagsUpdatedDTO
        deactivate PostService
        ForumController-->>Frontend: successResponse
        deactivate ForumController
        Frontend-->>User: Display Updated Post
        deactivate Frontend
    end
```
### Browse & Filter Posts
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant PostRepository
    participant Database
    
    %% Browse & Filter Posts
    User->>Frontend: Browse Posts with Filters
    activate Frontend
    Note over User,Frontend: Filters: tags, rating (1.4.5)<br/>Sorting (1.4.18): Top 7d by likes/helped,<br/>Newest, All-time most liked
    Frontend->>ForumController: getPosts(filters, sorting)
    activate ForumController
    ForumController->>PostService: retrievePosts(filters, sorting)
    activate PostService
    
    alt Top 7 days sorting requested (1.4.18)
        PostService->>PostRepository: findTopByLikesLast7Days(filters)
        activate PostRepository
        PostRepository->>Database: query(filters, likes DESC, created > now()-7days)
        activate Database
        Database-->>PostRepository: postsData
        deactivate Database
        PostRepository-->>PostService: postEntities
        deactivate PostRepository
        
    else Top 7 days by helped count (1.4.18)
        PostService->>PostRepository: findTopByHelpedLast7Days(filters)
        activate PostRepository
        PostRepository->>Database: query(filters, helpedCount DESC, created > now()-7days)
        activate Database
        Note over PostRepository,Database: Only meal plan posts<br/>have helped count (1.4.16)
        Database-->>PostRepository: postsData
        deactivate Database
        PostRepository-->>PostService: postEntities
        deactivate PostRepository
        
    else Newest sorting (1.4.18)
        PostService->>PostRepository: findNewest(filters)
        activate PostRepository
        PostRepository->>Database: query(filters, created DESC)
        activate Database
        Database-->>PostRepository: postsData
        deactivate Database
        PostRepository-->>PostService: postEntities
        deactivate PostRepository
        
    else All-time most liked (1.4.18)
        PostService->>PostRepository: findTopByLikesAllTime(filters)
        activate PostRepository
        PostRepository->>Database: query(filters, likes DESC)
        activate Database
        Database-->>PostRepository: postsData
        deactivate Database
        PostRepository-->>PostService: postEntities
        deactivate PostRepository
        
    else Rating sorting (1.4.5)
        PostService->>PostRepository: findByFilters(filters, "rating DESC")
        activate PostRepository
        PostRepository->>Database: query(filters, rating DESC)
        activate Database
        Database-->>PostRepository: postsData
        deactivate Database
        PostRepository-->>PostService: postEntities
        deactivate PostRepository
    end
    
    Note over PostService: Query time: ≤5s for ≤100k posts (1.4.18)
    
    PostService-->>ForumController: postDTOs
    deactivate PostService
    ForumController-->>Frontend: postsResponse
    deactivate ForumController
    Frontend-->>User: Display Filtered Posts
    deactivate Frontend
```
### Interact with Post
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ImpactService
    participant PostRepository
    participant Database
    
    User->>Frontend: Like/Unlike Post
    activate Frontend
    Frontend->>ForumController: toggleLike(userId, postId)
    activate ForumController
    ForumController->>PostService: togglePostLike(userId, postId)
    activate PostService
    PostService->>PostRepository: findById(postId)
    activate PostRepository
    PostRepository->>Database: query(postId)
    activate Database
    Database-->>PostRepository: postData
    deactivate Database
    PostRepository-->>PostService: postEntity
    deactivate PostRepository
    
    alt user already liked post
        PostService->>PostService: removeUserFromLikes(postEntity, userId)
        PostService->>PostRepository: save(updatedPost)
        activate PostRepository
        PostRepository->>Database: update(updatedPost, decrementLikes)
        activate Database
        Database-->>PostRepository: success
        deactivate Database
        PostRepository-->>PostService: updatedPost
        deactivate PostRepository
        
        PostService->>ImpactService: updateAuthorMetrics(postEntity.authorId)
        Note over ImpactService: Update within ≤60s (1.2.14)
        ImpactService-->>PostService: metricsUpdated
        
        PostService-->>ForumController: unlikedDTO
        ForumController-->>Frontend: successResponse
        Frontend->>Frontend: updateLikeButton("Like")
        Frontend-->>User: Display Unlike Status
        
    else user has not liked post
        PostService->>PostService: addUserToLikes(postEntity, userId)
        PostService->>PostRepository: save(updatedPost)
        activate PostRepository
        PostRepository->>Database: update(updatedPost, incrementLikes)
        activate Database
        Database-->>PostRepository: success
        deactivate Database
        PostRepository-->>PostService: updatedPost
        deactivate PostRepository
        
        PostService->>ImpactService: updateAuthorMetrics(postEntity.authorId)
        Note over ImpactService: Update within ≤60s (1.2.14)
        ImpactService-->>PostService: metricsUpdated
        
        PostService-->>ForumController: likedDTO
        ForumController-->>Frontend: successResponse
        Frontend->>Frontend: updateLikeButton("Unlike")
        Frontend-->>User: Display Like Status
    end
    
    deactivate PostService
    deactivate ForumController
    deactivate Frontend
```
### Mark Meal Plan as Helpful
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ImpactService
    participant PostRepository
    participant Database
    
    User->>Frontend: Click "This helped me" Button
    activate Frontend
    Note over User,Frontend: Only visible on meal plan posts (1.4.16)
    Frontend->>ForumController: markAsHelpful(userId, postId)
    activate ForumController
    ForumController->>PostService: addHelpedCount(userId, postId)
    activate PostService
    
    PostService->>PostRepository: findById(postId)
    activate PostRepository
    PostRepository->>Database: query(postId)
    activate Database
    Database-->>PostRepository: postData
    deactivate Database
    PostRepository-->>PostService: postEntity
    deactivate PostRepository
    
    alt not a meal plan post
        PostService-->>ForumController: invalidPostTypeError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else user already marked as helpful
        PostService-->>ForumController: alreadyMarkedError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display "Already marked as helpful"
    else valid action
        PostService->>PostService: addUserToHelpedList(postEntity, userId)
        PostService->>PostRepository: save(updatedPost)
        activate PostRepository
        PostRepository->>Database: update(postId, incrementHelpedCount)
        activate Database
        Note over PostRepository,Database: Store userId to prevent duplicates
        Database-->>PostRepository: success
        deactivate Database
        PostRepository-->>PostService: updatedPost
        deactivate PostRepository
        
        %% Update author's impact metrics (1.2.16)
        PostService->>ImpactService: updateHelpedCount(postEntity.authorId)
        activate ImpactService
        Note over ImpactService: Update within ≤60s (1.2.16)
        ImpactService-->>PostService: metricsUpdated
        deactivate ImpactService
        
        PostService-->>ForumController: helpedMarkedDTO
        deactivate PostService
        ForumController-->>Frontend: successResponse
        deactivate ForumController
        Frontend->>Frontend: updateHelpedCounter()
        Frontend-->>User: Display Updated Helped Count
        Note over Frontend,User: Button disabled after marking
        deactivate Frontend
    end
```
### View Top Posts This Week
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant CacheService
    participant PostRepository
    participant Database
    
    User->>Frontend: View Forum Homepage
    activate Frontend
    Frontend->>ForumController: getTopPostsThisWeek()
    activate ForumController
    ForumController->>PostService: retrieveTopPostsThisWeek()
    activate PostService
    
    PostService->>CacheService: getTopPostsCache()
    
    alt cache valid (less than 15 minutes old)
        CacheService-->>PostService: cachedTopPosts
        
    else cache stale or missing
        CacheService-->>PostService: cacheExpired
        
        PostService->>PostRepository: findTop5ByLikesLast7Days()
        activate PostRepository
        PostRepository->>Database: query(orderBy=likes DESC, limit=5)
        activate Database
        Database-->>PostRepository: topPostsData
        deactivate Database
        PostRepository-->>PostService: topPostsEntities
        deactivate PostRepository
        
        PostService->>CacheService: updateTopPostsCache(topPostsEntities)
        Note over CacheService: Cache TTL: 15 minutes (1.4.17)
        CacheService-->>PostService: cacheUpdated
    end
    
    PostService-->>ForumController: topPostsDTOs
    ForumController-->>Frontend: topPostsResponse
    Frontend-->>User: Display "Top this week" Module
    Note over Frontend,User: Shows top 5 posts
    
    deactivate PostService
    deactivate ForumController
    deactivate Frontend
```
### Report Post
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ModerationService
    participant PostRepository
    participant Database
    
    %% Report Post
    User->>Frontend: Report Post Form
    activate Frontend
    Note over User,Frontend: Reasons (1.4.8):<br/>a) Spam<br/>b) Misinformation<br/>c) Inappropriate Content
    Frontend->>ForumController: reportPost(userId, postId, reason, description)
    activate ForumController
    ForumController->>PostService: createReport(userId, postId, reason, description)
    activate PostService
    PostService->>PostService: validateReportReason(reason)
    
    alt invalid reason
        PostService-->>ForumController: validationError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Error
    else valid reason
        PostService->>PostRepository: saveReport(newReport, status="PENDING")
        activate PostRepository
        PostRepository->>Database: insert(newReport)
        activate Database
        Database-->>PostRepository: success
        deactivate Database
        PostRepository-->>PostService: savedReport
        deactivate PostRepository
        
        %% NEW: Acknowledge report immediately (1.4.9)
        PostService->>PostService: acknowledgeReport(savedReport)
        Note over PostService: Status set to "Acknowledged"
        
        %% NEW: Automated triage within 48 hours (1.4.9)
        PostService->>ModerationService: triageReport(savedReport)
        activate ModerationService
        Note over ModerationService: Report will be triaged by:<br/>1) Automated detection system, OR<br/>2) Assigned to Community Moderator<br/>Within 48 hours (1.4.9, 2.1.4)
        ModerationService-->>PostService: reportTriaged
        deactivate ModerationService
        
        PostService-->>ForumController: reportCreatedDTO
        deactivate PostService
        ForumController-->>Frontend: successResponse
        deactivate ForumController
        Frontend-->>User: Display Report Confirmation
        Note over Frontend,User: "Report acknowledged and<br/>will be reviewed within 48 hours"
        deactivate Frontend
    end
```
### Track Report Status
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant PostRepository
    participant Database
    
    %% Track Report Status
    User->>Frontend: View Reported Posts Section
    activate Frontend
    Note over User,Frontend: Access from profile (1.4.11)
    Frontend->>ForumController: getUserReports(userId)
    activate ForumController
    ForumController->>PostService: retrieveUserReports(userId)
    activate PostService
    PostService->>PostRepository: findReportsByUser(userId)
    activate PostRepository
    PostRepository->>Database: query(reporterId=userId, orderBy=created DESC)
    activate Database
    Database-->>PostRepository: reportsData
    deactivate Database
    PostRepository-->>PostService: reportEntities
    deactivate PostRepository
    
    PostService->>PostService: formatReportsWithStatus(reportEntities)
    Note over PostService: Include status (1.4.9, 1.4.11):<br/>- Acknowledged (logged in system)<br/>- Triaged (assigned/validated)<br/>- In Review<br/>- Resolved (with resolution details)
    
    PostService-->>ForumController: reportDTOs
    deactivate PostService
    ForumController-->>Frontend: reportsResponse
    deactivate ForumController
    Frontend-->>User: Display Reports with Status
    Note over Frontend,User: Each report shows:<br/>- Report reason<br/>- Current status<br/>- Submission date<br/>- Resolution (if completed)
    deactivate Frontend
```
### Submit Appeal for Flagged Content 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant ModerationService
    participant AppealRepository
    participant Database
    
    User->>Frontend: Submit Appeal for Flagged Post
    activate Frontend
    Note over User,Frontend: From post flagged notification<br/>or profile moderation history (1.8.12)
    Frontend->>ForumController: submitAppeal(userId, postId, appealReason)
    activate ForumController
    ForumController->>ModerationService: createAppeal(userId, postId, appealReason)
    activate ModerationService
    
    ModerationService->>ModerationService: validateAppealRequest(userId, postId)
    Note over ModerationService: Verify user owns the flagged post
    
    alt invalid appeal
        ModerationService-->>ForumController: validationError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else valid appeal
        ModerationService->>AppealRepository: saveAppeal(appealData, status="PENDING")
        activate AppealRepository
        AppealRepository->>Database: insert(appeal)
        activate Database
        Database-->>AppealRepository: success
        deactivate Database
        AppealRepository-->>ModerationService: savedAppeal
        deactivate AppealRepository
        
        ModerationService->>ModerationService: notifyModerators(appealData)
        Note over ModerationService: Alert Community Moderators<br/>and General Administrators (1.8.14)
        
        ModerationService-->>ForumController: appealCreatedDTO
        deactivate ModerationService
        ForumController-->>Frontend: successResponse
        deactivate ForumController
        Frontend-->>User: Display Appeal Confirmation
        Note over Frontend,User: "Appeal submitted successfully.<br/>You can track status in your account" (1.8.13)
        deactivate Frontend
    end
```
### Track Appeal Status
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant UserController
    participant ModerationService
    participant AppealRepository
    participant Database
    
    User->>Frontend: View Appeal Status
    activate Frontend
    Note over User,Frontend: From user account/profile
    Frontend->>UserController: getAppeals(userId)
    activate UserController
    UserController->>ModerationService: retrieveUserAppeals(userId)
    activate ModerationService
    
    ModerationService->>AppealRepository: findAppealsByUser(userId)
    activate AppealRepository
    AppealRepository->>Database: query(userId, orderBy=created DESC)
    activate Database
    Database-->>AppealRepository: appealsData
    deactivate Database
    AppealRepository-->>ModerationService: appealEntities
    deactivate AppealRepository
    
    ModerationService->>ModerationService: formatAppealsWithStatus(appealEntities)
    Note over ModerationService: Include status (1.8.13):<br/>- Pending (awaiting review)<br/>- Accepted (flag removed)<br/>- Rejected (flag upheld)
    
    ModerationService-->>UserController: appealsDTOs
    deactivate ModerationService
    UserController-->>Frontend: appealsResponse
    deactivate UserController
    Frontend-->>User: Display Appeals with Status
    Note over Frontend,User: Each appeal shows:<br/>- Original post content<br/>- Flag reason<br/>- Appeal reason<br/>- Current status<br/>- Resolution (if decided)
    deactivate Frontend
```
### Comment on Post 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant PostService
    participant ModerationService
    participant CommentRepository
    participant Database
    
    User->>Frontend: Submit Comment
    activate Frontend
    Note over User,Frontend: Optional: Post anonymously (1.4.15)
    Frontend->>ForumController: addComment(userId, postId, commentText, isAnonymous)
    activate ForumController
    ForumController->>PostService: createComment(userId, postId, commentText, isAnonymous)
    activate PostService
    PostService->>PostService: validateComment(commentText)
    
    alt invalid comment
        PostService-->>ForumController: validationError
        ForumController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Error
    else valid comment
        PostService->>ModerationService: detectHarmfulContent(commentText)
        ModerationService->>ModerationService: runSentimentAnalysis(commentText)
        
        alt harmful content detected
            ModerationService-->>PostService: harmfulContentDetected(reason)
            PostService-->>ForumController: commentFlaggedDTO
            ForumController-->>Frontend: flaggedResponse(reason)
            Frontend-->>User: Display Flag Notice & Appeal Option
            
        else content approved
            ModerationService-->>PostService: contentApproved
            
            alt isAnonymous = true
                PostService->>PostService: maskAuthorIdentity(userId)
                Note over PostService: Store userId but hide from display
            end
            
            PostService->>CommentRepository: save(newComment)
            activate CommentRepository
            CommentRepository->>Database: insert(comment)
            activate Database
            Database-->>CommentRepository: success
            deactivate Database
            CommentRepository-->>PostService: savedComment
            deactivate CommentRepository
            
            PostService-->>ForumController: commentCreatedDTO
            ForumController-->>Frontend: successResponse
            Frontend-->>User: Display New Comment
            Note over Frontend,User: Shows author or "Anonymous"
        end
    end
    
    deactivate PostService
    deactivate ForumController
    deactivate Frontend
```
### View Personalized Feed
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ForumController
    participant FeedService
    participant UserService
    participant PostService
    participant Database
    
    User->>Frontend: View Personalized Feed
    activate Frontend
    Frontend->>ForumController: getPersonalizedFeed(userId, pagination)
    activate ForumController
    ForumController->>FeedService: generatePersonalizedFeed(userId, pagination)
    activate FeedService
    
    %% Get users followed by current user (1.4.19)
    FeedService->>UserService: getFollowedUsers(userId)
    activate UserService
    UserService->>Database: query(followRelationships WHERE followerId=userId)
    activate Database
    Database-->>UserService: followedUserIds
    deactivate Database
    UserService-->>FeedService: followedUsersDTO
    deactivate UserService
    
    %% Get posts from followed users (1.4.19.a)
    FeedService->>PostService: getPostsByAuthors(followedUserIds, pagination)
    activate PostService
    PostService->>Database: query(posts WHERE authorId IN followedUserIds, orderBy=created DESC)
    activate Database
    Database-->>PostService: postsFromFollowedUsers
    deactivate Database
    PostService-->>FeedService: followedUsersPosts
    deactivate PostService
    
    %% Get posts liked by followed users (1.4.19.a)
    FeedService->>PostService: getPostsLikedBy(followedUserIds, pagination)
    activate PostService
    PostService->>Database: query(likes WHERE userId IN followedUserIds, orderBy=timestamp DESC)
    activate Database
    Database-->>PostService: likedPostIds
    deactivate Database
    PostService->>Database: query(posts WHERE id IN likedPostIds)
    activate Database
    Database-->>PostService: likedPosts
    deactivate Database
    PostService-->>FeedService: postsLikedByFollowed
    deactivate PostService
    
    %% Merge and deduplicate (1.4.19.b)
    FeedService->>FeedService: mergeAndDeduplicatePosts(followedUsersPosts, postsLikedByFollowed)
    Note over FeedService: Remove duplicates by post ID<br/>Sort by timestamp DESC<br/>Apply pagination
    
    %% Add context for each post
    FeedService->>FeedService: addFeedContext(mergedPosts, followedUserIds)
    Note over FeedService: For each post, indicate:<br/>"Posted by [username] (following)"<br/>"Liked by [username] (following)"
    
    FeedService-->>ForumController: personalizedFeedDTO
    Note over FeedService,ForumController: Includes: posts with context,<br/>pagination info, total count
    deactivate FeedService
    
    ForumController-->>Frontend: feedResponse
    deactivate ForumController
    Frontend-->>User: Display Personalized Feed
    Note over Frontend,User: Shows posts with context:<br/>- From followed users<br/>- Liked by followed users<br/>- No duplicates (1.4.19.b)<br/>- Chronological order (1.4.19.a)
    deactivate Frontend
```
## Use Case 5: Meal Planner
### Open Meal Planner
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant UserService
    participant Database
    
    %% Open Meal Planner
    User->>Frontend: Access Meal Planner
    activate Frontend
    Frontend->>MealPlannerController: getUserPreferences(userId)
    activate MealPlannerController
    MealPlannerController->>UserService: getUserDietaryPreferences(userId)
    activate UserService
    UserService->>Database: query(userId)
    activate Database
    Note over UserService,Database: Get: dietary preferences,<br/>allergens, budget settings
    Database-->>UserService: userData
    deactivate Database
    UserService-->>MealPlannerController: userPreferencesDTO
    deactivate UserService
    MealPlannerController-->>Frontend: userPreferencesResponse
    deactivate MealPlannerController
    Frontend-->>User: Display Meal Planner Interface
    Note over Frontend,User: Shows current preferences,<br/>saved meal plans, generate option
    deactivate Frontend
```
### Set Budget
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant UserService
    participant Database
    
    %% Set Budget
    User->>Frontend: Set Budget Amount and Duration
    activate Frontend
    Note over User,Frontend: Optional budget (1.5.1):<br/>Weekly or Monthly
    Frontend->>MealPlannerController: setMealPlanBudget(userId, amount, duration)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: updateBudget(userId, amount, duration)
    activate MealPlanService
    MealPlanService->>MealPlanService: validateBudget(amount, duration)
    Note over MealPlanService: Validate: amount > 0,<br/>duration in ["weekly", "monthly"]
    
    alt invalid budget
        MealPlanService-->>MealPlannerController: validationError
        MealPlannerController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else valid budget
        MealPlanService->>UserService: updateUserBudgetPreference(userId, amount, duration)
        activate UserService
        UserService->>Database: update(userId, budgetPreferences)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>MealPlanService: budgetUpdated
        deactivate UserService
        
        MealPlanService-->>MealPlannerController: budgetUpdatedDTO
        deactivate MealPlanService
        MealPlannerController-->>Frontend: successResponse
        deactivate MealPlannerController
        Frontend-->>User: Display Budget Confirmation
        Note over Frontend,User: Budget can be skipped (optional)
        deactivate Frontend
    end
```
### Specify Dietary Preferences
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant RecipeService
    participant UserService
    participant MealPlanRepository
    participant Database
    %% Specify Dietary Preferences
    User->>Frontend: Update Dietary Preferences
    activate Frontend
    Frontend->>MealPlannerController: updateDietaryPreferences(userId, preferences)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: updatePreferences(userId, preferences)
    activate MealPlanService
    MealPlanService->>UserService: updateUserDietaryPreferences(userId, preferences)
    activate UserService
    UserService-->>MealPlanService: preferencesUpdatedDTO
    deactivate UserService
    MealPlanService-->>MealPlannerController: preferencesUpdatedDTO
    deactivate MealPlanService
    MealPlannerController-->>Frontend: successResponse
    deactivate MealPlannerController
    Frontend-->>User: Display Updated Preferences
    deactivate Frontend
```
### Generate Meal Plan
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant RecipeService
    participant UserService
    participant MealPlanRepository
    participant Database
    
    %% Generate Meal Plan
    User->>Frontend: Request Meal Plan Generation
    activate Frontend
    Note over User,Frontend: Specify: week start date,<br/>optional budget
    Frontend->>MealPlannerController: generateMealPlan(userId, weekStartDate, parameters)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: createMealPlan(userId, weekStartDate, parameters)
    activate MealPlanService
    
    %% Get user preferences
    MealPlanService->>UserService: getUserDietaryPreferences(userId)
    activate UserService
    UserService-->>MealPlanService: userPreferencesDTO
    Note over UserService,MealPlanService: Includes: dietary options,<br/>allergens, budget (optional)
    deactivate UserService
    
    %% Get compatible recipes
    MealPlanService->>RecipeService: getCompatibleRecipes(preferences)
    activate RecipeService
    RecipeService->>Database: query(dietaryFilters, allergenExclusions)
    activate Database
    Database-->>RecipeService: compatibleRecipesData
    deactivate Database
    RecipeService-->>MealPlanService: compatibleRecipesDTO
    deactivate RecipeService
    
    %% NEW: Deterministic recipe selection (1.5.3)
    MealPlanService->>MealPlanService: generateSeed(userId, weekStartDate)
    Note over MealPlanService: Seed = userId + weekStartISO<br/>Same seed always produces same results (1.5.3)
    
    MealPlanService->>MealPlanService: selectRecipesDeterministically(compatibleRecipes, seed)
    Note over MealPlanService: Use seeded pseudo-random algorithm:<br/>- Filter by dietary preferences<br/>- Exclude allergens<br/>- Select recipes for 7 days
    
    %% Calculate nutritional targets (1.5.3)
    MealPlanService->>MealPlanService: calculateNutritionalTargets(userPreferencesDTO)
    Note over MealPlanService: Target macronutrients within ±10%<br/>of recommended daily needs (1.5.3)
    
    MealPlanService->>MealPlanService: assignRecipesToMealPlan(selectedRecipes, targets)
    Note over MealPlanService: Assign recipes to days/meals<br/>to meet nutritional targets
    
    MealPlanService->>MealPlanService: calculateNutritionalSummary(mealPlan)
    Note over MealPlanService: Aggregate: total macros, micros,<br/>calories per day and per week
    
    alt budget specified
        MealPlanService->>MealPlanService: validateBudget(mealPlan, budgetAmount)
        Note over MealPlanService: Check if total cost fits budget
        
        alt exceeds budget
            MealPlanService->>MealPlanService: adjustRecipesForBudget(mealPlan, seed)
            Note over MealPlanService: Replace expensive recipes<br/>while maintaining seed determinism
        end
    end
    
    %% Save meal plan
    MealPlanService->>MealPlanRepository: save(newMealPlan)
    activate MealPlanRepository
    MealPlanRepository->>Database: insert(mealPlan)
    activate Database
    Note over MealPlanRepository,Database: Store: seed, selected recipes,<br/>nutrition summary, total cost
    Database-->>MealPlanRepository: success
    deactivate Database
    MealPlanRepository-->>MealPlanService: savedMealPlan
    deactivate MealPlanRepository
    
    MealPlanService-->>MealPlannerController: mealPlanCreatedDTO
    deactivate MealPlanService
    MealPlannerController-->>Frontend: mealPlanResponse
    deactivate MealPlannerController
    Frontend-->>User: Display Generated Meal Plan
    Note over Frontend,User: Shows: daily meals, nutrition summary,<br/>total cost, save & share options
    deactivate Frontend
```
### Regenerate Same Meal Plan
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant MealPlanRepository
    participant Database
    
    User->>Frontend: Request to Regenerate Previous Meal Plan
    activate Frontend
    Note over User,Frontend: User wants same meal plan for same week
    Frontend->>MealPlannerController: regenerateMealPlan(userId, weekStartDate)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: regenerateWithSameSeed(userId, weekStartDate)
    activate MealPlanService
    
    MealPlanService->>MealPlanRepository: findByUserAndWeek(userId, weekStartDate)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(userId, weekStartDate)
    activate Database
    Database-->>MealPlanRepository: existingMealPlanData
    deactivate Database
    
    alt meal plan exists
        MealPlanRepository-->>MealPlanService: existingMealPlan
        MealPlanService-->>MealPlannerController: existingMealPlanDTO
        Note over MealPlanService: Return cached meal plan (identical to original)
        
    else no meal plan exists
        MealPlanRepository-->>MealPlanService: notFound
        
        MealPlanService->>MealPlanService: generateSeed(userId, weekStartDate)
        Note over MealPlanService: Same seed = userId + weekStartISO
        
        MealPlanService->>MealPlanService: generateMealPlan(seed)
        Note over MealPlanService: Execute deterministic algorithm
        
        MealPlanService->>MealPlanRepository: save(regeneratedMealPlan)
        MealPlanRepository->>Database: insert(mealPlan)
        activate Database
        Database-->>MealPlanRepository: success
        deactivate Database
        MealPlanRepository-->>MealPlanService: savedMealPlan
        
        MealPlanService-->>MealPlannerController: regeneratedMealPlanDTO
    end
    
    deactivate MealPlanRepository
    MealPlannerController-->>Frontend: mealPlanResponse
    Frontend-->>User: Display Meal Plan (Identical to Original)
    
    deactivate MealPlanService
    deactivate MealPlannerController
    deactivate Frontend
```
### View Nutritional Summary
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant RecipeService
    participant MealPlanRepository
    participant Database
    
    %% View Nutritional Summary
    User->>Frontend: Request Nutritional Summary
    activate Frontend
    Frontend->>MealPlannerController: getMealPlanNutrition(mealPlanId)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: calculateNutrition(mealPlanId)
    activate MealPlanService
    MealPlanService->>MealPlanRepository: findById(mealPlanId)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(mealPlanId)
    activate Database
    Database-->>MealPlanRepository: mealPlanData
    deactivate Database
    MealPlanRepository-->>MealPlanService: mealPlanEntity
    deactivate MealPlanRepository
    
    %% Get detailed nutrition for recipes
    MealPlanService->>RecipeService: getRecipesNutrition(recipeIds)
    activate RecipeService
    RecipeService-->>MealPlanService: recipesNutritionData
    deactivate RecipeService
    
    MealPlanService->>MealPlanService: aggregateNutritionData(recipesNutritionData)
    Note over MealPlanService: Calculate (1.5.5):<br/>- Total macros (protein, carbs, fat)<br/>- Total micronutrients<br/>- Daily averages<br/>- Per-meal breakdown
    
    MealPlanService-->>MealPlannerController: nutritionSummaryDTO
    deactivate MealPlanService
    MealPlannerController-->>Frontend: nutritionSummaryResponse
    deactivate MealPlannerController
    Frontend-->>User: Display Nutritional Summary
    Note over Frontend,User: Shows: daily nutrition,<br/>weekly totals, macros balance
    deactivate Frontend
```
### Save Meal Plan
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant MealPlanRepository
    participant Database
    
    %% Save Meal Plan
    User->>Frontend: Save Meal Plan
    activate Frontend
    Note over User,Frontend: Save for reuse (1.5.4)
    Frontend->>MealPlannerController: saveMealPlan(userId, mealPlanId)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: saveUserMealPlan(userId, mealPlanId)
    activate MealPlanService
    
    MealPlanService->>MealPlanRepository: findById(mealPlanId)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(mealPlanId)
    activate Database
    Database-->>MealPlanRepository: mealPlanData
    deactivate Database
    MealPlanRepository-->>MealPlanService: mealPlanEntity
    deactivate MealPlanRepository
    
    alt user not owner
        MealPlanService-->>MealPlannerController: unauthorizedError
        MealPlannerController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else user is owner
        MealPlanService->>MealPlanRepository: updateSavedStatus(mealPlanId, isSaved=true)
        activate MealPlanRepository
        MealPlanRepository->>Database: update(mealPlanId, isSaved=true, savedAt=now())
        activate Database
        Note over MealPlanRepository,Database: Mark as saved for easy access<br/>and reuse (1.5.4)
        Database-->>MealPlanRepository: success
        deactivate Database
        MealPlanRepository-->>MealPlanService: updatedMealPlan
        deactivate MealPlanRepository
        
        MealPlanService-->>MealPlannerController: mealPlanSavedDTO
        deactivate MealPlanService
        MealPlannerController-->>Frontend: successResponse
        deactivate MealPlannerController
        Frontend-->>User: Display Save Confirmation
        Note over Frontend,User: Meal plan added to saved list<br/>for future reuse
        deactivate Frontend
    end
```
### Share Meal Plan
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant ForumController
    participant PostService
    participant ImpactService
    participant MealPlanRepository
    participant Database
    
    %% Share Meal Plan
    User->>Frontend: Share Meal Plan as Post
    activate Frontend
    Note over User,Frontend: Share to forum (1.5.2)
    Frontend->>MealPlannerController: shareMealPlan(userId, mealPlanId)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: shareMealPlanAsPost(userId, mealPlanId)
    activate MealPlanService
    MealPlanService->>MealPlanRepository: findById(mealPlanId)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(mealPlanId)
    activate Database
    Database-->>MealPlanRepository: mealPlanData
    deactivate Database
    MealPlanRepository-->>MealPlanService: mealPlanEntity
    deactivate MealPlanRepository
    
    alt user not owner
        MealPlanService-->>MealPlannerController: unauthorizedError
        MealPlannerController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else user is owner
        %% Create forum post with meal plan tag (1.4.7.c)
        MealPlanService->>MealPlanService: formatMealPlanForPost(mealPlanEntity)
        Note over MealPlanService: Include: recipes, nutrition summary,<br/>cost, week details
        
        MealPlanService->>ForumController: createPost(userId, mealPlanData, tag="Meal Plan")
        activate ForumController
        ForumController->>PostService: createNewPost(userId, mealPlanData)
        activate PostService
        
        PostService->>Database: insert(post, tag="Meal Plan", helpedCount=0)
        activate Database
        Note over PostService,Database: Initialize helpedCount=0 for<br/>"This helped me" feature (1.4.16)
        Database-->>PostService: success
        deactivate Database
        
        PostService-->>ForumController: postCreatedDTO
        deactivate PostService
        ForumController-->>MealPlanService: postCreatedDTO
        deactivate ForumController
        
        %% Update user's impact metrics (1.2.14)
        MealPlanService->>ImpactService: incrementPostCount(userId)
        activate ImpactService
        Note over ImpactService: Update within ≤60s (1.2.14)
        ImpactService-->>MealPlanService: metricsUpdated
        deactivate ImpactService
        
        MealPlanService-->>MealPlannerController: mealPlanSharedDTO
        deactivate MealPlanService
        MealPlannerController-->>Frontend: successResponse
        deactivate MealPlannerController
        Frontend-->>User: Display Share Confirmation
        Note over Frontend,User: Meal plan posted to forum<br/>with "This helped me" button enabled
        deactivate Frontend
    end
```
### View Saved Meal Plans
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant MealPlanRepository
    participant Database
    
    User->>Frontend: View Saved Meal Plans
    activate Frontend
    Frontend->>MealPlannerController: getSavedMealPlans(userId)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: retrieveSavedMealPlans(userId)
    activate MealPlanService
    
    MealPlanService->>MealPlanRepository: findSavedByUser(userId)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(userId, isSaved=true, orderBy=savedAt DESC)
    activate Database
    Database-->>MealPlanRepository: savedMealPlansData
    deactivate Database
    MealPlanRepository-->>MealPlanService: mealPlanEntities
    deactivate MealPlanRepository
    
    MealPlanService->>MealPlanService: formatMealPlansForDisplay(mealPlanEntities)
    Note over MealPlanService: Include: week dates, nutrition summary,<br/>total cost, recipe count
    
    MealPlanService-->>MealPlannerController: savedMealPlansDTOs
    deactivate MealPlanService
    MealPlannerController-->>Frontend: savedMealPlansResponse
    deactivate MealPlannerController
    Frontend-->>User: Display Saved Meal Plans
    Note over Frontend,User: Shows list with:<br/>- Week dates<br/>- Quick nutrition summary<br/>- Reuse/View/Delete options
    deactivate Frontend
```
### Reuse Saved Meal Plan
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant MealPlannerController
    participant MealPlanService
    participant RecipeService
    participant MealPlanRepository
    participant Database
    
    User->>Frontend: Reuse Saved Meal Plan
    activate Frontend
    Note over User,Frontend: Apply to new week
    Frontend->>MealPlannerController: reuseMealPlan(userId, mealPlanId, newWeekStartDate)
    activate MealPlannerController
    MealPlannerController->>MealPlanService: duplicateMealPlan(userId, mealPlanId, newWeekStartDate)
    activate MealPlanService
    
    MealPlanService->>MealPlanRepository: findById(mealPlanId)
    activate MealPlanRepository
    MealPlanRepository->>Database: query(mealPlanId)
    activate Database
    Database-->>MealPlanRepository: originalMealPlanData
    deactivate Database
    MealPlanRepository-->>MealPlanService: originalMealPlan
    deactivate MealPlanRepository
    
    alt user not owner
        MealPlanService-->>MealPlannerController: unauthorizedError
        MealPlannerController-->>Frontend: errorResponse
        Frontend-->>User: Display Error
    else user is owner
        %% Create new meal plan with same recipes
        MealPlanService->>MealPlanService: cloneMealPlan(originalMealPlan, newWeekStartDate)
        Note over MealPlanService: Copy: recipes, structure<br/>Update: week dates
        
        %% Recalculate costs with current prices
        MealPlanService->>RecipeService: getCurrentRecipeCosts(recipeIds)
        activate RecipeService
        RecipeService-->>MealPlanService: updatedCosts
        deactivate RecipeService
        
        MealPlanService->>MealPlanService: updateNutritionSummary(clonedMealPlan)
        MealPlanService->>MealPlanService: updateTotalCost(clonedMealPlan, updatedCosts)
        
        MealPlanService->>MealPlanRepository: save(clonedMealPlan)
        activate MealPlanRepository
        MealPlanRepository->>Database: insert(clonedMealPlan)
        activate Database
        Database-->>MealPlanRepository: success
        deactivate Database
        MealPlanRepository-->>MealPlanService: savedClonedMealPlan
        deactivate MealPlanRepository
        
        MealPlanService-->>MealPlannerController: mealPlanReusedDTO
        deactivate MealPlanService
        MealPlannerController-->>Frontend: successResponse
        deactivate MealPlannerController
        Frontend-->>User: Display New Meal Plan
        Note over Frontend,User: Same meals, updated week,<br/>recalculated costs
        deactivate Frontend
    end
```
## Use Case 7: Account Management
### User Registration
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant EmailService
    participant UserRepository
    participant Database
    
    %% User Registration
    User->>Frontend: Submit Registration Form
    activate Frontend
    Note over User,Frontend: Required (1.7.1):<br/>- Email address<br/>- Unique username<br/>- Secure password
    Frontend->>AuthController: register(email, username, password)
    activate AuthController
    AuthController->>UserService: registerUser(email, username, password)
    activate UserService
    UserService->>UserService: validateInput(email, username, password)
    Note over UserService: Validate: email format,<br/>username uniqueness, password strength
    
    UserService->>UserRepository: findByUsername(username)
    activate UserRepository
    UserRepository->>Database: query(username)
    activate Database
    Database-->>UserRepository: result
    deactivate Database
    UserRepository-->>UserService: usernameExists
    deactivate UserRepository
    
    UserService->>UserRepository: findByEmail(email)
    activate UserRepository
    UserRepository->>Database: query(email)
    activate Database
    Database-->>UserRepository: result
    deactivate Database
    UserRepository-->>UserService: emailExists
    deactivate UserRepository
    
    alt username or email exists
        UserService-->>AuthController: registrationError
        AuthController-->>Frontend: errorResponse
        Frontend-->>User: Display Error Message
    else valid registration
        UserService->>UserService: hashPassword(password)
        Note over UserService: Use bcrypt (2.4.9)
        
        UserService->>UserRepository: save(newUser, status="PENDING_VERIFICATION")
        activate UserRepository
        Note over UserRepository: User cannot login until verified (1.7.6)
        UserRepository->>Database: insert(newUser)
        activate Database
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: savedUser
        deactivate UserRepository
        
        %% NEW: Send authentication email (1.7.6)
        UserService->>EmailService: sendAuthenticationEmail(email, verificationToken)
        activate EmailService
        Note over EmailService: Email contains verification link
        EmailService-->>UserService: emailSent
        deactivate EmailService
        
        UserService-->>AuthController: userCreated
        deactivate UserService
        AuthController-->>Frontend: successResponse
        deactivate AuthController
        Frontend-->>User: Display Success Message
        Note over Frontend,User: "Check your email to complete registration"
        deactivate Frontend
    end
```
### Email Authentication
```mermaid
sequenceDiagram
    actor User
    participant EmailClient
    participant AuthController
    participant UserService
    participant UserRepository
    participant Database
    
    %% Email Authentication (1.7.6)
    User->>EmailClient: Reply to Authentication Email
    activate EmailClient
    Note over User,EmailClient: User replies to verification email<br/>as specified in 1.7.6
    EmailClient->>AuthController: verifyEmailReply(userId, token)
    activate AuthController
    AuthController->>UserService: verifyEmail(userId, token)
    activate UserService
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    alt invalid or expired token
        UserService-->>AuthController: verificationError
        AuthController-->>EmailClient: errorResponse
        EmailClient-->>User: Display Error
    else valid token
        UserService->>UserService: validateToken(token)
        UserService->>UserRepository: activateUser(userId)
        activate UserRepository
        UserRepository->>Database: update(userId, status="ACTIVE", isVerified=true)
        activate Database
        Note over UserRepository,Database: Complete sign-up procedure (1.7.6)
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: updatedUser
        deactivate UserRepository
        
        UserService-->>AuthController: verificationComplete
        deactivate UserService
        AuthController-->>EmailClient: successResponse
        deactivate AuthController
        EmailClient-->>User: Confirmation Message
        Note over EmailClient,User: "Account verified!<br/>You can now log in"
        deactivate EmailClient
    end
```
### Login
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant UserRepository
    participant Database
    
    %% Login
    User->>Frontend: Submit Login Form
    activate Frontend
    Note over User,Frontend: Required (1.7.2):<br/>- Username<br/>- Password
    Frontend->>AuthController: login(username, password)
    activate AuthController
    AuthController->>UserService: authenticateUser(username, password)
    activate UserService
    UserService->>UserRepository: findByUsername(username)
    activate UserRepository
    UserRepository->>Database: query(username)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    alt user not found
        UserService-->>AuthController: authenticationError
        AuthController-->>Frontend: errorResponse
        Frontend-->>User: Display "Invalid credentials"
    else user found
        %% NEW: Check verification status (1.7.6)
        alt user not verified
            UserService-->>AuthController: accountNotVerifiedError
            AuthController-->>Frontend: errorResponse
            Frontend-->>User: Display "Please verify your email first"
        else user verified
            UserService->>UserService: verifyPassword(password, userEntity.passwordHash)
            Note over UserService: Use bcrypt comparison (2.4.9)
            
            alt password incorrect
                UserService-->>AuthController: authenticationError
                AuthController-->>Frontend: errorResponse
                Frontend-->>User: Display "Invalid credentials"
            else password correct
                UserService->>UserService: generateToken(userEntity)
                Note over UserService: Generate JWT or session token
                
                %% Log login action (2.4.12)
                UserService->>Database: logAction(userId, "LOGIN", timestamp)
                activate Database
                Database-->>UserService: logged
                deactivate Database
                
                UserService-->>AuthController: authToken
                deactivate UserService
                AuthController-->>Frontend: loginSuccess(authToken)
                deactivate AuthController
                Frontend->>Frontend: storeToken(authToken)
                Frontend-->>User: Redirect to Dashboard
                deactivate Frontend
            end
        end
    end
```
### Logout
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant Database
    
    %% Logout
    User->>Frontend: Click Logout
    activate Frontend
    Frontend->>AuthController: logout(userId, token)
    activate AuthController
    AuthController->>UserService: logoutUser(userId, token)
    activate UserService
    
    %% Invalidate token
    UserService->>UserService: invalidateToken(token)
    Note over UserService: Add token to blacklist or<br/>remove from active sessions
    
    %% Log logout action (2.4.12)
    UserService->>Database: logAction(userId, "LOGOUT", timestamp)
    activate Database
    Database-->>UserService: logged
    deactivate Database
    
    UserService-->>AuthController: logoutSuccess
    deactivate UserService
    AuthController-->>Frontend: successResponse
    deactivate AuthController
    
    Frontend->>Frontend: clearToken()
    Frontend->>Frontend: clearUserData()
    Frontend-->>User: Redirect to Login Page
    deactivate Frontend
```
### Change Password 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant UserRepository
    participant Database
    
    %% Change Password
    User->>Frontend: Submit Password Change Form
    activate Frontend
    Note over User,Frontend: Required (1.7.4):<br/>- Current password<br/>- New password<br/>- Confirm new password
    Frontend->>AuthController: changePassword(userId, currentPassword, newPassword)
    activate AuthController
    AuthController->>UserService: updatePassword(userId, currentPassword, newPassword)
    activate UserService
    
    UserService->>UserRepository: findById(userId)
    activate UserRepository
    UserRepository->>Database: query(userId)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    %% Verify current password
    UserService->>UserService: verifyPassword(currentPassword, userEntity.passwordHash)
    
    alt current password incorrect
        UserService-->>AuthController: incorrectPasswordError
        AuthController-->>Frontend: errorResponse
        Frontend-->>User: Display "Current password is incorrect"
    else current password correct
        %% Validate new password
        UserService->>UserService: validatePassword(newPassword)
        Note over UserService: Check strength, requirements
        
        alt new password invalid
            UserService-->>AuthController: validationError
            AuthController-->>Frontend: errorResponse
            Frontend-->>User: Display Validation Error
        else new password valid
            %% Hash and save new password
            UserService->>UserService: hashPassword(newPassword)
            Note over UserService: Use bcrypt (2.4.9)
            
            UserService->>UserRepository: updatePassword(userId, newPasswordHash)
            activate UserRepository
            UserRepository->>Database: update(userId, passwordHash)
            activate Database
            Database-->>UserRepository: success
            deactivate Database
            UserRepository-->>UserService: updated
            deactivate UserRepository
            
            %% Log password change (2.4.12)
            UserService->>Database: logAction(userId, "PASSWORD_CHANGE", timestamp)
            activate Database
            Database-->>UserService: logged
            deactivate Database
            
            UserService-->>AuthController: passwordUpdated
            deactivate UserService
            AuthController-->>Frontend: successResponse
            deactivate AuthController
            Frontend-->>User: Display "Password changed successfully"
            deactivate Frontend
        end
    end
```
### Password Reset
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant EmailService
    participant UserRepository
    participant Database
    
    %% Password Reset Request
    User->>Frontend: Request Password Reset
    activate Frontend
    Note over User,Frontend: Enter registered email (1.7.5)
    Frontend->>AuthController: requestPasswordReset(email)
    activate AuthController
    AuthController->>UserService: initiatePasswordReset(email)
    activate UserService
    UserService->>UserRepository: findByEmail(email)
    activate UserRepository
    UserRepository->>Database: query(email)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    alt user not found
        %% Don't reveal if email exists (security)
        UserService-->>AuthController: resetInitiated
        AuthController-->>Frontend: successResponse
        Frontend-->>User: Display "Check your email"
        Note over Frontend,User: Generic message for security
    else user found
        %% Generate temporary password (1.7.5)
        UserService->>UserService: generateTemporaryPassword()
        Note over UserService: Generate secure random password
        
        UserService->>UserService: hashPassword(temporaryPassword)
        Note over UserService: Use bcrypt (2.4.9)
        
        UserService->>UserRepository: updatePassword(userId, temporaryPasswordHash)
        activate UserRepository
        UserRepository->>Database: update(userId, passwordHash, requirePasswordChange=true)
        activate Database
        Note over UserRepository,Database: Flag account to require<br/>password change on next login
        Database-->>UserRepository: success
        deactivate Database
        UserRepository-->>UserService: updated
        deactivate UserRepository
        
        %% Send new password to registered email (1.7.5)
        UserService->>EmailService: sendTemporaryPassword(email, temporaryPassword)
        activate EmailService
        Note over EmailService: Email contains temporary password<br/>and instructions to change it
        EmailService-->>UserService: emailSent
        deactivate EmailService
        
        %% Log password reset request (2.4.12)
        UserService->>Database: logAction(userId, "PASSWORD_RESET_REQUEST", timestamp)
        activate Database
        Database-->>UserService: logged
        deactivate Database
        
        UserService-->>AuthController: resetInitiated
        deactivate UserService
        AuthController-->>Frontend: successResponse
        deactivate AuthController
        Frontend-->>User: Display "Check your email for new password"
        deactivate Frontend
    end
```
### Login with Temporary Password 
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant UserRepository
    participant Database
    
    User->>Frontend: Login with Temporary Password
    activate Frontend
    Note over User,Frontend: Use temporary password from email
    Frontend->>AuthController: login(username, temporaryPassword)
    activate AuthController
    AuthController->>UserService: authenticateUser(username, temporaryPassword)
    activate UserService
    
    UserService->>UserRepository: findByUsername(username)
    activate UserRepository
    UserRepository->>Database: query(username)
    activate Database
    Database-->>UserRepository: userData
    deactivate Database
    UserRepository-->>UserService: userEntity
    deactivate UserRepository
    
    UserService->>UserService: verifyPassword(temporaryPassword, userEntity.passwordHash)
    
    alt password correct and requirePasswordChange = true
        UserService->>UserService: generateToken(userEntity)
        
        UserService->>Database: logAction(userId, "LOGIN_TEMPORARY_PASSWORD", timestamp)
        activate Database
        Database-->>UserService: logged
        deactivate Database
        
        UserService-->>AuthController: authToken(requirePasswordChange=true)
        AuthController-->>Frontend: loginSuccess(authToken, requirePasswordChange=true)
        
        Frontend->>Frontend: storeToken(authToken)
        Frontend-->>User: Redirect to Change Password Page
        Note over Frontend,User: Force password change before accessing features
        
    else password incorrect
        UserService-->>AuthController: authenticationError
        AuthController-->>Frontend: errorResponse
        Frontend-->>User: Display "Invalid credentials"
    end
    
    deactivate UserService
    deactivate AuthController
    deactivate Frontend
```
### Delete Account
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant AuthController
    participant UserService
    participant RecipeService
    participant PostService
    participant FileService
    participant Database
    
    User->>Frontend: Request Account Deletion
    activate Frontend
    Note over User,Frontend: Requires password confirmation
    Frontend->>Frontend: showConfirmationDialog()
    Frontend-->>User: Display Warning & Confirmation
    Note over Frontend,User: "This will permanently delete<br/>all your data. Are you sure?"
    
    User->>Frontend: Confirm Deletion & Enter Password
    Frontend->>AuthController: deleteAccount(userId, password)
    activate AuthController
    AuthController->>UserService: deleteUserAccount(userId, password)
    activate UserService
    
    %% Verify password
    UserService->>UserService: verifyPassword(userId, password)
    
    alt password incorrect
        UserService-->>AuthController: authenticationError
        AuthController-->>Frontend: errorResponse
        Frontend-->>User: Display "Incorrect password"
    else password correct
        %% Delete all associated data (2.4.4)
        
        %% Delete posts and comments
        UserService->>PostService: deleteUserPosts(userId)
        activate PostService
        PostService->>Database: delete(posts WHERE authorId=userId)
        activate Database
        Database-->>PostService: deleted
        deactivate Database
        PostService->>Database: delete(comments WHERE authorId=userId)
        activate Database
        Database-->>PostService: deleted
        deactivate Database
        PostService-->>UserService: postsDeleted
        deactivate PostService
        
        %% Delete recipes
        UserService->>RecipeService: deleteUserRecipes(userId)
        activate RecipeService
        RecipeService->>Database: delete(recipes WHERE authorId=userId)
        activate Database
        Database-->>RecipeService: deleted
        deactivate Database
        RecipeService-->>UserService: recipesDeleted
        deactivate RecipeService
        
        %% Delete shopping lists and meal plans
        UserService->>Database: delete(shoppingLists WHERE userId=userId)
        activate Database
        Database-->>UserService: deleted
        deactivate Database
        
        UserService->>Database: delete(mealPlans WHERE userId=userId)
        activate Database
        Database-->>UserService: deleted
        deactivate Database
        
        %% Delete profile photo and certificates
        UserService->>FileService: deleteUserFiles(userId)
        activate FileService
        FileService-->>UserService: filesDeleted
        deactivate FileService
        
        %% Delete account preferences and profile
        UserService->>Database: delete(userPreferences WHERE userId=userId)
        activate Database
        Database-->>UserService: deleted
        deactivate Database
        
        %% Finally delete user account
        UserService->>Database: delete(users WHERE userId=userId)
        activate Database
        Database-->>UserService: deleted
        deactivate Database
        
        %% Log account deletion before deletion (2.4.12)
        UserService->>Database: logAction(userId, "ACCOUNT_DELETED", timestamp)
        activate Database
        Note over Database: Final log entry before account removal
        Database-->>UserService: logged
        deactivate Database
        
        UserService-->>AuthController: accountDeleted
        deactivate UserService
        AuthController-->>Frontend: successResponse
        deactivate AuthController
        
        Frontend->>Frontend: clearAllUserData()
        Frontend-->>User: Redirect to Homepage
        Note over Frontend,User: "Account deleted successfully"
        deactivate Frontend
    end
```
## Use Case 8: Moderation
### Access Moderation Dashboard
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModeratorService
    participant UserService
    participant Database
    
    %% Access Moderation Dashboard
    Moderator->>Frontend: Access Moderation Dashboard
    activate Frontend
    Frontend->>ModeratorController: getModeratorDashboard(userId)
    activate ModeratorController
    ModeratorController->>ModeratorService: retrieveDashboardData(userId)
    activate ModeratorService
    
    %% Verify moderator role (1.8.1, 1.8.2)
    ModeratorService->>UserService: verifyModeratorStatus(userId)
    activate UserService
    UserService->>Database: query(userId, roles)
    activate Database
    Database-->>UserService: userRoles
    deactivate Database
    Note over UserService: Check if user has any moderator role:<br/>- General Administrator<br/>- System Administrator<br/>- Content Administrator<br/>- Data Administrator<br/>- Community Moderator
    UserService-->>ModeratorService: moderatorStatusDTO
    deactivate UserService
    
    alt not a moderator
        ModeratorService-->>ModeratorController: unauthorizedError
        ModeratorController-->>Frontend: errorResponse
        Frontend-->>Moderator: Display Access Denied
    else is a moderator
        %% Get tasks based on role (1.8.3)
        ModeratorService->>ModeratorService: getDashboardTasksByRole(userRoles)
        
        %% Content Administrator & Community Moderator tasks
        alt has Content/Community role
            ModeratorService->>Database: getPendingReports()
            activate Database
            Database-->>ModeratorService: reportsData
            deactivate Database
            
            ModeratorService->>Database: getPendingAppeals()
            activate Database
            Note over ModeratorService,Database: Get appeals submitted by users (1.8.12-1.8.14)
            Database-->>ModeratorService: appealsData
            deactivate Database
            
            ModeratorService->>Database: getAutomatedFlags()
            activate Database
            Note over ModeratorService,Database: Get posts flagged by automated<br/>detection system (1.8.10)
            Database-->>ModeratorService: flaggedContent
            deactivate Database
        end
        
        %% Data Administrator & Community Moderator tasks
        alt has Data/Community role
            ModeratorService->>Database: getPendingFoodSubmissions()
            activate Database
            Note over ModeratorService,Database: New food items awaiting<br/>approval (1.8.4)
            Database-->>ModeratorService: foodSubmissionsData
            deactivate Database
        end
        
        %% Community Moderator tasks
        alt has Community Moderator role
            ModeratorService->>Database: getPendingCertificates()
            activate Database
            Note over ModeratorService,Database: Profession tag certificates<br/>awaiting verification (1.8.5)
            Database-->>ModeratorService: certificatesData
            deactivate Database
            
            ModeratorService->>Database: getReportedUsers()
            activate Database
            Note over ModeratorService,Database: User reports (1.2.11)
            Database-->>ModeratorService: userReportsData
            deactivate Database
        end
        
        %% System Administrator tasks
        alt has System Administrator role
            ModeratorService->>Database: getSystemHealth()
            activate Database
            Note over ModeratorService,Database: System metrics, backup status
            Database-->>ModeratorService: systemHealthData
            deactivate Database
        end
        
        ModeratorService->>ModeratorService: calculateModerationStats()
        Note over ModeratorService: Calculate:<br/>- Pending items count<br/>- Average resolution time<br/>- SLA compliance (48hr, 2.1.4)
        
        ModeratorService-->>ModeratorController: dashboardDataDTO
        deactivate ModeratorService
        ModeratorController-->>Frontend: dashboardResponse
        deactivate ModeratorController
        Frontend-->>Moderator: Display Role-Based Dashboard
        Note over Frontend,Moderator: Shows tasks based on<br/>moderator's assigned role(s)
        deactivate Frontend
    end
```
### Review Food Submission
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant FoodService
    participant Database
    
    %% Review Food Submission
    Moderator->>Frontend: Review Food Submission
    activate Frontend
    Note over Moderator,Frontend: Content Administrator or<br/>Community Moderator (1.8.4)
    Frontend->>ModeratorController: getFoodSubmissionDetails(submissionId)
    activate ModeratorController
    ModeratorController->>FoodService: retrieveSubmissionDetails(submissionId)
    activate FoodService
    FoodService->>Database: query(submissionId)
    activate Database
    Database-->>FoodService: submissionData
    deactivate Database
    FoodService-->>ModeratorController: submissionDetailsDTO
    Note over FoodService,ModeratorController: Includes: all nutritional data,<br/>calculated nutrition score,<br/>submitter info, submission date
    deactivate FoodService
    ModeratorController-->>Frontend: submissionDetailsResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Submission Details
    deactivate Frontend
```
### Approve Food Submission
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant FoodService
    participant PriceService
    participant ModeratorService
    participant Database
    
    %% Approve Food Submission with Price (1.8.17)
    Moderator->>Frontend: Approve Submission & Set/Correct Price
    activate Frontend
    Note over Moderator,Frontend: Moderator reviews Base Price<br/>and Serving Size (1.8.17)
    Frontend->>ModeratorController: approveSubmission(moderatorId, submissionId, basePrice, priceUnit, servingSize)
    activate ModeratorController
    ModeratorController->>FoodService: approveSubmission(moderatorId, submissionId, basePrice, priceUnit, servingSize)
    activate FoodService
    
    %% Validate price data (1.1.9.2)
    FoodService->>FoodService: validatePriceData(basePrice, priceUnit)
    
    %% Update submission status
    FoodService->>Database: update(submissionId, status="APPROVED")
    activate Database
    Database-->>FoodService: success
    deactivate Database
    
    %% Convert to active food item (1.1.2.1)
    FoodService->>FoodService: convertToFoodItem(submissionData, basePrice, priceUnit, servingSize)
    FoodService->>Database: insert(newFoodItem, status="ACTIVE", basePrice, priceUnit, servingSize)
    activate Database
    Database-->>FoodService: foodItemId
    deactivate Database
    
    %% Auto-assign price category (1.1.5.3)
    FoodService->>PriceService: calculatePriceCategory(foodItemId, basePrice, priceUnit)
    activate PriceService
    PriceService-->>FoodService: categoryAssigned
    deactivate PriceService
    
    %% Audit log (1.1.5.5, 1.8.17)
    FoodService->>Database: logPriceSetDuringApproval(foodItemId, moderatorId, basePrice, timestamp)
    activate Database
    Note over Database: Log: moderator set price during<br/>approval, edits are audit-logged
    Database-->>FoodService: logged
    deactivate Database
    
    %% Log moderation action (1.8.9, 2.4.12)
    FoodService->>ModeratorService: logModerationAction(moderatorId, submissionId, "APPROVED")
    activate ModeratorService
    ModeratorService->>Database: insert(moderationHistory)
    activate Database
    Note over ModeratorService,Database: Store: action type, moderator ID,<br/>target ID, timestamp, reason
    Database-->>ModeratorService: logged
    deactivate Database
    ModeratorService-->>FoodService: actionLogged
    deactivate ModeratorService
    
    FoodService-->>ModeratorController: approvalSuccessDTO
    deactivate FoodService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Approval Confirmation
    Note over Frontend,Moderator: Shows: food item activated,<br/>price & category set
    deactivate Frontend
```
### Reject Food Submission
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant FoodService
    participant ModeratorService
    participant NotificationService
    participant Database
    
    Moderator->>Frontend: Reject Submission with Reason
    activate Frontend
    Frontend->>ModeratorController: rejectSubmission(moderatorId, submissionId, reason)
    activate ModeratorController
    ModeratorController->>FoodService: rejectSubmission(moderatorId, submissionId, reason)
    activate FoodService
    
    %% Update submission status
    FoodService->>Database: update(submissionId, status="REJECTED", rejectionReason=reason)
    activate Database
    Database-->>FoodService: success
    deactivate Database
    
    %% Notify submitter
    FoodService->>NotificationService: notifySubmitter(submitterId, submissionId, reason)
    activate NotificationService
    NotificationService-->>FoodService: notified
    deactivate NotificationService
    
    %% Log moderation action (1.8.9, 2.4.12)
    FoodService->>ModeratorService: logModerationAction(moderatorId, submissionId, "REJECTED", reason)
    activate ModeratorService
    ModeratorService->>Database: insert(moderationHistory)
    activate Database
    Database-->>ModeratorService: logged
    deactivate Database
    ModeratorService-->>FoodService: actionLogged
    deactivate ModeratorService
    
    FoodService-->>ModeratorController: rejectionSuccessDTO
    deactivate FoodService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Rejection Confirmation
    deactivate Frontend
```
### Verify Profession Tag Certificate
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant UserService
    participant Database
    
    %% Verify Profession Tag Certificate
    Moderator->>Frontend: Review Certificate
    activate Frontend
    Note over Moderator,Frontend: Community Moderator only (1.8.5)
    Frontend->>ModeratorController: getCertificateDetails(certificateId)
    activate ModeratorController
    ModeratorController->>UserService: retrieveCertificateDetails(certificateId)
    activate UserService
    UserService->>Database: query(certificateId)
    activate Database
    Database-->>UserService: certificateData
    deactivate Database
    UserService-->>ModeratorController: certificateDetailsDTO
    Note over UserService,ModeratorController: Includes: certificate file,<br/>profession tag type, user info,<br/>submission date
    deactivate UserService
    ModeratorController-->>Frontend: certificateDetailsResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Certificate Details
    Note over Frontend,Moderator: Show certificate image/PDF,<br/>user profile, profession claimed
    deactivate Frontend
```
### Approve Certificate
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant UserService
    participant ModeratorService
    participant NotificationService
    participant Database
    
    %% Approve Certificate
    Moderator->>Frontend: Approve Certificate
    activate Frontend
    Frontend->>ModeratorController: approveCertificate(moderatorId, certificateId)
    activate ModeratorController
    ModeratorController->>UserService: approveCertificate(moderatorId, certificateId)
    activate UserService
    
    %% Update certificate status
    UserService->>Database: update(certificateId, status="VERIFIED")
    activate Database
    Database-->>UserService: success
    deactivate Database
    
    %% Update user's profession tag (1.2.9)
    UserService->>Database: update(userId, professionTag="VERIFIED")
    activate Database
    Note over UserService,Database: Remove "Unverified" badge,<br/>mark tag as verified
    Database-->>UserService: success
    deactivate Database
    
    %% Notify user
    UserService->>NotificationService: notifyUser(userId, "certificateApproved")
    activate NotificationService
    NotificationService-->>UserService: notified
    deactivate NotificationService
    
    %% Log moderation action (1.8.9, 2.4.12)
    UserService->>ModeratorService: logModerationAction(moderatorId, certificateId, "CERTIFICATE_APPROVED")
    activate ModeratorService
    ModeratorService->>Database: insert(moderationHistory)
    activate Database
    Database-->>ModeratorService: logged
    deactivate Database
    ModeratorService-->>UserService: actionLogged
    deactivate ModeratorService
    
    UserService-->>ModeratorController: approvalSuccessDTO
    deactivate UserService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Approval Confirmation
    deactivate Frontend
```
### Reject Certificate
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant UserService
    participant ModeratorService
    participant NotificationService
    participant Database
    
    Moderator->>Frontend: Reject Certificate with Reason
    activate Frontend
    Frontend->>ModeratorController: rejectCertificate(moderatorId, certificateId, reason)
    activate ModeratorController
    ModeratorController->>UserService: rejectCertificate(moderatorId, certificateId, reason)
    activate UserService
    
    %% Update certificate status
    UserService->>Database: update(certificateId, status="REJECTED", rejectionReason=reason)
    activate Database
    Database-->>UserService: success
    deactivate Database
    
    %% Remove profession tag
    UserService->>Database: update(userId, removeProfessionTag=true)
    activate Database
    Database-->>UserService: success
    deactivate Database
    
    %% Notify user
    UserService->>NotificationService: notifyUser(userId, "certificateRejected", reason)
    activate NotificationService
    NotificationService-->>UserService: notified
    deactivate NotificationService
    
    %% Log moderation action (1.8.9, 2.4.12)
    UserService->>ModeratorService: logModerationAction(moderatorId, certificateId, "CERTIFICATE_REJECTED", reason)
    activate ModeratorService
    ModeratorService->>Database: insert(moderationHistory)
    activate Database
    Database-->>ModeratorService: logged
    deactivate Database
    ModeratorService-->>UserService: actionLogged
    deactivate ModeratorService
    
    UserService-->>ModeratorController: rejectionSuccessDTO
    deactivate UserService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Rejection Confirmation
    deactivate Frontend
```
### Review Reported Post
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModeratorService
    participant PostService
    participant UserService
    participant Database
    
    %% Review Reported Post
    Moderator->>Frontend: View Report/Flag Details
    activate Frontend
    Note over Moderator,Frontend: Can be user report or<br/>automated flag (1.8.10)
    Frontend->>ModeratorController: getReportDetails(reportId)
    activate ModeratorController
    ModeratorController->>ModeratorService: retrieveReportDetails(reportId)
    activate ModeratorService
    ModeratorService->>Database: query(reportId)
    activate Database
    Database-->>ModeratorService: reportData
    deactivate Database
    
    Note over ModeratorService: Report includes (1.8.7):<br/>- Report reason<br/>- Reporting user details (or "System" for automated)<br/>- Timestamp<br/>- Flagging source (user/automated)
    
    %% Get post content
    ModeratorService->>PostService: getPostDetails(reportData.postId)
    activate PostService
    PostService-->>ModeratorService: postDetailsDTO
    deactivate PostService
    
    %% Get reporter details
    alt not automated flag
        ModeratorService->>UserService: getUserDetails(reportData.reporterId)
        activate UserService
        UserService-->>ModeratorService: reporterDetailsDTO
        deactivate UserService
    end
    
    %% Get post author details
    ModeratorService->>UserService: getUserDetails(postDetailsDTO.authorId)
    activate UserService
    UserService-->>ModeratorService: authorDetailsDTO
    deactivate UserService
    
    %% Get moderation history (1.8.9)
    ModeratorService->>Database: getModerationHistory(postId, authorId)
    activate Database
    Note over ModeratorService,Database: Get previous actions on this post<br/>and author's moderation history
    Database-->>ModeratorService: historyData
    deactivate Database
    
    ModeratorService-->>ModeratorController: reportDetailsDTO
    deactivate ModeratorService
    ModeratorController-->>Frontend: reportDetailsResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Full Report Details
    Note over Frontend,Moderator: Shows: post content, report reason,<br/>reporter info, author history,<br/>previous actions
    deactivate Frontend
```
### Take Moderation Action
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModeratorService
    participant PostService
    participant UserService
    participant NotificationService
    participant Database
    
    %% Take Moderation Action
    Moderator->>Frontend: Select Action & Provide Reason
    activate Frontend
    Note over Moderator,Frontend: Actions (1.4.10, 1.8.8):<br/>- Warning<br/>- Post removal<br/>- Account suspension<br/>- Account ban
    Frontend->>ModeratorController: takeAction(moderatorId, reportId, action, reason)
    activate ModeratorController
    ModeratorController->>ModeratorService: executeModeratorAction(moderatorId, reportId, action, reason)
    activate ModeratorService
    
    ModeratorService->>Database: query(reportId)
    activate Database
    Database-->>ModeratorService: reportData
    deactivate Database
    
    %% Execute action based on type
    alt action == "WARN_USER"
        ModeratorService->>UserService: warnUser(reportData.authorId, reason)
        activate UserService
        UserService->>Database: insert(warning, userId, reason, timestamp)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>ModeratorService: userWarned
        deactivate UserService
        
    else action == "REMOVE_POST"
        ModeratorService->>PostService: removePost(reportData.postId, reason)
        activate PostService
        PostService->>Database: update(postId, status="REMOVED", reason)
        activate Database
        Database-->>PostService: success
        deactivate Database
        PostService-->>ModeratorService: postRemoved
        deactivate PostService
        
    else action == "SUSPEND_USER"
        ModeratorService->>UserService: suspendUser(reportData.authorId, duration, reason)
        activate UserService
        UserService->>Database: update(userId, status="SUSPENDED", suspendUntil, reason)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>ModeratorService: userSuspended
        deactivate UserService
        
    else action == "BAN_USER"
        ModeratorService->>UserService: banUser(reportData.authorId, reason)
        activate UserService
        UserService->>Database: update(userId, status="BANNED", reason)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>ModeratorService: userBanned
        deactivate UserService
    end
    
    %% Record moderation action in history (1.8.9, 2.4.12)
    ModeratorService->>Database: insert(moderationHistory)
    activate Database
    Note over ModeratorService,Database: Store: moderator ID, action type,<br/>target (post/user), reason, timestamp
    Database-->>ModeratorService: historyRecorded
    deactivate Database
    
    %% Update report status to "RESOLVED" (1.4.9)
    ModeratorService->>Database: update(reportId, status="RESOLVED", resolution=action, resolvedAt=now())
    activate Database
    Note over ModeratorService,Database: Mark as resolved with decision<br/>visible to reporter (1.4.11)
    Database-->>ModeratorService: reportResolved
    deactivate Database
    
    %% Check SLA compliance (2.1.4)
    ModeratorService->>ModeratorService: checkSLACompliance(reportData.createdAt)
    Note over ModeratorService: Verify resolution within 48 hours<br/>of formal review start (2.1.4)
    
    %% Notify affected user (1.2.12)
    ModeratorService->>NotificationService: notifyUser(authorId, action, reason)
    activate NotificationService
    Note over NotificationService: User can see in moderation history (1.2.12)
    NotificationService-->>ModeratorService: notified
    deactivate NotificationService
    
    %% Notify reporter of resolution (1.4.11)
    alt not automated flag
        ModeratorService->>NotificationService: notifyReporter(reporterId, resolution)
        activate NotificationService
        NotificationService-->>ModeratorService: notified
        deactivate NotificationService
    end
    
    ModeratorService-->>ModeratorController: actionCompletedDTO
    deactivate ModeratorService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Action Confirmation
    Note over Frontend,Moderator: Shows: action taken, SLA status,<br/>notifications sent
    deactivate Frontend
```

### Review Appeal
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant PostService
    participant Database
    
    Moderator->>Frontend: Review Appeal
    activate Frontend
    Note over Moderator,Frontend: Community Moderator or<br/>General Administrator (1.8.14)
    Frontend->>ModeratorController: getAppealDetails(appealId)
    activate ModeratorController
    ModeratorController->>ModerationService: retrieveAppealDetails(appealId)
    activate ModerationService
    
    ModerationService->>Database: query(appealId)
    activate Database
    Database-->>ModerationService: appealData
    deactivate Database
    
    %% Get original flagged post
    ModerationService->>PostService: getPostDetails(appealData.postId)
    activate PostService
    PostService-->>ModerationService: postDetailsDTO
    deactivate PostService
    
    %% Get original flag reason
    ModerationService->>Database: getFlagDetails(postId)
    activate Database
    Note over ModerationService,Database: Get: flag reason, source<br/>(automated/user), timestamp
    Database-->>ModerationService: flagData
    deactivate Database
    
    %% Get user's appeal reason
    Note over ModerationService: Appeal includes (1.8.12):<br/>- Original post content<br/>- Flag reason<br/>- User's appeal justification<br/>- Submission date
    
    ModerationService-->>ModeratorController: appealDetailsDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: appealDetailsResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Appeal Details
    Note over Frontend,Moderator: Shows all context for<br/>informed decision (1.8.16)
    deactivate Frontend
```
### Approve Appeal
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant PostService
    participant NotificationService
    participant Database
    
    Moderator->>Frontend: Approve Appeal
    activate Frontend
    Note over Moderator,Frontend: Remove flag and publish post
    Frontend->>ModeratorController: approveAppeal(moderatorId, appealId, justification)
    activate ModeratorController
    ModeratorController->>ModerationService: approveUserAppeal(moderatorId, appealId, justification)
    activate ModerationService
    
    ModerationService->>Database: query(appealId)
    activate Database
    Database-->>ModerationService: appealData
    deactivate Database
    
    %% Override flag and publish post (1.8.14)
    ModerationService->>PostService: removeFlagAndPublish(appealData.postId)
    activate PostService
    PostService->>Database: update(postId, status="PUBLISHED", flagRemoved=true)
    activate Database
    Database-->>PostService: success
    deactivate Database
    PostService-->>ModerationService: postPublished
    deactivate PostService
    
    %% Update appeal status (1.8.13)
    ModerationService->>Database: update(appealId, status="ACCEPTED", moderatorId, justification, resolvedAt=now())
    activate Database
    Note over ModerationService,Database: Status visible to user in<br/>account appeals section (1.8.13)
    Database-->>ModerationService: updated
    deactivate Database
    
    %% Log moderation action (1.8.9, 2.4.12)
    ModerationService->>Database: insert(moderationHistory, action="APPEAL_APPROVED")
    activate Database
    Database-->>ModerationService: logged
    deactivate Database
    
    %% Notify user (1.8.13)
    ModerationService->>NotificationService: notifyUser(userId, "appealApproved")
    activate NotificationService
    NotificationService-->>ModerationService: notified
    deactivate NotificationService
    
    ModerationService-->>ModeratorController: appealApprovedDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Approval Confirmation
    deactivate Frontend
```
### Reject Appeal
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant NotificationService
    participant Database
    
    Moderator->>Frontend: Reject Appeal with Justification
    activate Frontend
    Note over Moderator,Frontend: Uphold original flag decision<br/>(with inclusive review per 1.8.16)
    Frontend->>ModeratorController: rejectAppeal(moderatorId, appealId, justification)
    activate ModeratorController
    ModeratorController->>ModerationService: rejectUserAppeal(moderatorId, appealId, justification)
    activate ModerationService
    
    ModerationService->>Database: query(appealId)
    activate Database
    Database-->>ModerationService: appealData
    deactivate Database
    
    %% Update appeal status (1.8.13)
    ModerationService->>Database: update(appealId, status="REJECTED", moderatorId, justification, resolvedAt=now())
    activate Database
    Note over ModerationService,Database: Status and justification visible<br/>to user (1.8.13)
    Database-->>ModerationService: updated
    deactivate Database
    
    %% Log moderation action (1.8.9, 2.4.12)
    ModerationService->>Database: insert(moderationHistory, action="APPEAL_REJECTED")
    activate Database
    Database-->>ModerationService: logged
    deactivate Database
    
    %% Notify user with detailed justification (1.8.13)
    ModerationService->>NotificationService: notifyUser(userId, "appealRejected", justification)
    activate NotificationService
    Note over NotificationService: Include clear explanation<br/>respecting user perspective (1.8.16)
    NotificationService-->>ModerationService: notified
    deactivate NotificationService
    
    ModerationService-->>ModeratorController: appealRejectedDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Rejection Confirmation
    deactivate Frontend
```
### View Moderation History 
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant Database
    
    Moderator->>Frontend: View Moderation History
    activate Frontend
    Note over Moderator,Frontend: Filter by: user, post, date range,<br/>action type, moderator
    Frontend->>ModeratorController: getModerationHistory(filters)
    activate ModeratorController
    ModeratorController->>ModerationService: retrieveModerationHistory(filters)
    activate ModerationService
    
    ModerationService->>Database: queryModerationHistory(filters, orderBy=timestamp DESC)
    activate Database
    Note over ModerationService,Database: Get all historical actions (1.8.9):<br/>- Report reviews<br/>- Post removals<br/>- Warnings<br/>- Bans/suspensions<br/>- Certificate approvals/rejections<br/>- Food item approvals/rejections<br/>- Appeal decisions
    Database-->>ModerationService: historyData
    deactivate Database
    
    ModerationService->>ModerationService: formatHistoryForDisplay(historyData)
    Note over ModerationService: Include: action type, target,<br/>moderator, reason, timestamp,<br/>outcome
    
    ModerationService-->>ModeratorController: historyDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: historyResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Moderation History
    Note over Frontend,Moderator: Searchable, filterable table<br/>showing all past moderation actions
    deactivate Frontend
```
### Review User Report 
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant UserService
    participant Database
    
    Moderator->>Frontend: Review User Report
    activate Frontend
    Note over Moderator,Frontend: Report types (1.2.11):<br/>a) Invalid certificate<br/>b) Misleading information
    Frontend->>ModeratorController: getUserReportDetails(reportId)
    activate ModeratorController
    ModeratorController->>ModerationService: retrieveUserReportDetails(reportId)
    activate ModerationService
    
    ModerationService->>Database: query(reportId)
    activate Database
    Database-->>ModerationService: userReportData
    deactivate Database
    
    %% Get reported user details
    ModerationService->>UserService: getUserProfile(userReportData.reportedUserId)
    activate UserService
    UserService-->>ModerationService: reportedUserProfile
    Note over UserService,ModerationService: Include: profession tags, certificates,<br/>store info (if applicable)
    deactivate UserService
    
    %% Get reporter details
    ModerationService->>UserService: getUserProfile(userReportData.reporterId)
    activate UserService
    UserService-->>ModerationService: reporterProfile
    deactivate UserService
    
    %% Get user's moderation history (1.8.9)
    ModerationService->>Database: getUserModerationHistory(reportedUserId)
    activate Database
    Database-->>ModerationService: userHistory
    deactivate Database
    
    alt report type = "Invalid certificate"
        ModerationService->>Database: getCertificateDetails(reportedUserId)
        activate Database
        Database-->>ModerationService: certificateData
        deactivate Database
    else report type = "Misleading information"
        ModerationService->>Database: getStoreOrProfileInfo(reportedUserId)
        activate Database
        Database-->>ModerationService: storeProfileData
        deactivate Database
    end
    
    ModerationService-->>ModeratorController: userReportDetailsDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: reportDetailsResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display User Report Details
    Note over Frontend,Moderator: Shows: report reason, description,<br/>user profiles, evidence, history
    deactivate Frontend
```
### Take Action on Reported User
```mermaid
sequenceDiagram
    actor Moderator
    participant Frontend
    participant ModeratorController
    participant ModerationService
    participant UserService
    participant NotificationService
    participant Database
    
    Moderator->>Frontend: Take Action on User Report
    activate Frontend
    Note over Moderator,Frontend: Actions:<br/>- Remove certificate<br/>- Remove profession tag<br/>- Correct store information<br/>- Warning<br/>- Suspension<br/>- Ban
    Frontend->>ModeratorController: takeActionOnUser(moderatorId, reportId, action, reason)
    activate ModeratorController
    ModeratorController->>ModerationService: executeUserAction(moderatorId, reportId, action, reason)
    activate ModerationService
    
    ModerationService->>Database: query(reportId)
    activate Database
    Database-->>ModerationService: userReportData
    deactivate Database
    
    alt action == "REMOVE_CERTIFICATE"
        ModerationService->>UserService: removeCertificate(reportedUserId, reason)
        activate UserService
        UserService->>Database: update(certificateId, status="REMOVED", reason)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService->>Database: update(userId, professionTag=null)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>ModerationService: certificateRemoved
        deactivate UserService
        
    else action == "REMOVE_PROFESSION_TAG"
        ModerationService->>UserService: removeProfessionTag(reportedUserId, reason)
        activate UserService
        UserService->>Database: update(userId, professionTag=null, reason)
        activate Database
        Database-->>UserService: success
        deactivate Database
        UserService-->>ModerationService: tagRemoved
        deactivate UserService
        
    else action == "CORRECT_STORE_INFO"
        ModerationService->>UserService: flagStoreInfoForCorrection(reportedUserId, reason)
        activate UserService
        UserService-->>ModerationService: flagged
        deactivate UserService
        
    else action == "WARN_USER"
        ModerationService->>UserService: warnUser(reportedUserId, reason)
        activate UserService
        UserService-->>ModerationService: userWarned
        deactivate UserService
        
    else action == "SUSPEND_USER"
        ModerationService->>UserService: suspendUser(reportedUserId, duration, reason)
        activate UserService
        UserService-->>ModerationService: userSuspended
        deactivate UserService
        
    else action == "BAN_USER"
        ModerationService->>UserService: banUser(reportedUserId, reason)
        activate UserService
        UserService-->>ModerationService: userBanned
        deactivate UserService
    end
    
    %% Record action in history (1.8.9, 2.4.12)
    ModerationService->>Database: insert(moderationHistory)
    activate Database
    Database-->>ModerationService: logged
    deactivate Database
    
    %% Update report status
    ModerationService->>Database: update(reportId, status="RESOLVED", resolution=action, resolvedAt=now())
    activate Database
    Database-->>ModerationService: updated
    deactivate Database
    
    %% Notify affected user (1.2.12)
    ModerationService->>NotificationService: notifyUser(reportedUserId, action, reason)
    activate NotificationService
    NotificationService-->>ModerationService: notified
    deactivate NotificationService
    
    %% Notify reporter
    ModerationService->>NotificationService: notifyReporter(reporterId, resolution)
    activate NotificationService
    NotificationService-->>ModerationService: notified
    deactivate NotificationService
    
    ModerationService-->>ModeratorController: actionCompletedDTO
    deactivate ModerationService
    ModeratorController-->>Frontend: successResponse
    deactivate ModeratorController
    Frontend-->>Moderator: Display Action Confirmation
    deactivate Frontend
```
### Monitor SLA Compliance
```mermaid
sequenceDiagram
    participant Scheduler
    participant ModerationService
    participant NotificationService
    participant Database
    
    %% Automated SLA Monitoring
    Scheduler->>ModerationService: checkSLACompliance()
    activate ModerationService
    Note over Scheduler,ModerationService: Runs every hour
    
    %% Check pending reports approaching 48-hour limit
    ModerationService->>Database: queryPendingReportsApproachingSLA()
    activate Database
    Note over ModerationService,Database: Find reports/appeals in<br/>"formal review" > 40 hours
    Database-->>ModerationService: approachingDeadlineReports
    deactivate Database
    
    alt reports approaching deadline
        loop For each report
            ModerationService->>NotificationService: alertModerators(reportId, timeRemaining)
            activate NotificationService
            Note over NotificationService: Notify assigned moderators<br/>or escalate to General Admin
            NotificationService-->>ModerationService: notified
            deactivate NotificationService
        end
    end
    
    %% Check for SLA violations
    ModerationService->>Database: querySLAViolations()
    activate Database
    Note over ModerationService,Database: Find reports/appeals in<br/>"formal review" > 48 hours (2.1.4)
    Database-->>ModerationService: violatedReports
    deactivate Database
    
    alt violations found
        ModerationService->>NotificationService: escalateToGeneralAdmin(violatedReports)
        activate NotificationService
        Note over NotificationService: Critical alert to General Administrator
        NotificationService-->>ModerationService: escalated
        deactivate NotificationService
        
        ModerationService->>Database: logSLAViolations(violatedReports)
        activate Database
        Note over Database: Track SLA compliance metrics
        Database-->>ModerationService: logged
        deactivate Database
    end
    
    %% Generate SLA compliance report
    ModerationService->>ModerationService: generateComplianceReport()
    Note over ModerationService: Calculate:<br/>- Average resolution time<br/>- SLA compliance rate<br/>- Overdue reports count
    
    ModerationService-->>Scheduler: checkComplete
    deactivate ModerationService
```

## Use Case 9: Nutrition Tracking

### Access Nutrition Tracking Page
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant UserService
    participant Database
    
    User->>Frontend: Access Nutrition Tracking Page
    activate Frontend
    Frontend->>NutritionController: getNutritionTrackingData(userId, date)
    activate NutritionController
    NutritionController->>NutritionService: retrieveDailyTracking(userId, date)
    activate NutritionService
    
    %% Get user's personalized targets (1.9.3)
    NutritionService->>UserService: getNutritionTargets(userId)
    activate UserService
    UserService->>Database: query(userId, nutritionTargets)
    activate Database
    Database-->>UserService: targetsData
    deactivate Database
    
    alt targetsData exists
        UserService-->>NutritionService: existingTargets
    else no targets (first use per 1.9.3.1)
        UserService->>UserService: calculatePersonalizedTargets(userProfile)
        Note over UserService: Calculate from:<br/>- Height<br/>- Weight<br/>- Activity level<br/>Include max safe thresholds (1.9.3.3)
        UserService->>Database: saveTargets(userId, calculatedTargets)
        activate Database
        Database-->>UserService: saved
        deactivate Database
        UserService-->>NutritionService: newTargets
    end
    deactivate UserService
    
    %% Get daily meal logs (1.9.1)
    NutritionService->>Database: queryMealLogs(userId, date)
    activate Database
    Note over NutritionService,Database: Get logs for:<br/>- Breakfast<br/>- Lunch<br/>- Dinner<br/>- Snacks
    Database-->>NutritionService: mealLogsData
    deactivate Database
    
    %% Calculate daily totals (1.9.2)
    NutritionService->>NutritionService: calculateDailyTotals(mealLogsData)
    Note over NutritionService: Sum macros and micros<br/>across all meals
    
    %% Calculate meal-level breakdowns (1.9.2)
    NutritionService->>NutritionService: calculateMealBreakdowns(mealLogsData)
    
    %% Prepare visualization data (1.9.4)
    NutritionService->>NutritionService: prepareVisualizationData(dailyTotals, targets)
    Note over NutritionService: Create:<br/>- Circular progress for macros<br/>- Bar indicators for micros<br/>- Color codes (green/yellow/red)<br/>- Daily summary card
    
    NutritionService-->>NutritionController: trackingDataDTO
    Note over NutritionService,NutritionController: Includes: targets, logs,<br/>totals, visualizations
    deactivate NutritionService
    
    NutritionController-->>Frontend: trackingResponse
    deactivate NutritionController
    Frontend-->>User: Display Nutrition Tracking Page
    Note over Frontend,User: Shows:<br/>- Meal categories with food items<br/>- Daily totals vs targets<br/>- Visual progress indicators<br/>- Warnings for exceeded thresholds
    deactivate Frontend
```

### Log Food Item to Meal
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant FoodService
    participant Database
    
    User->>Frontend: Add Food Item to Meal
    activate Frontend
    Note over User,Frontend: User selects:<br/>- Food item<br/>- Meal category (Breakfast/Lunch/Dinner/Snacks)<br/>- Quantity & serving size
    Frontend->>NutritionController: logMealItem(userId, date, mealCategory, foodItemId, quantity, servingSize)
    activate NutritionController
    
    NutritionController->>NutritionService: addMealEntry(userId, date, mealCategory, foodItemId, quantity, servingSize)
    activate NutritionService
    
    %% Get food item nutrition data from Food Database (1.9.7.1)
    NutritionService->>FoodService: getFoodNutritionData(foodItemId)
    activate FoodService
    FoodService->>Database: query(foodItemId)
    activate Database
    Database-->>FoodService: foodItemData
    deactivate Database
    FoodService-->>NutritionService: nutritionDataDTO
    Note over FoodService,NutritionService: Canonical data from Food Database<br/>following 1.1.8 standards
    deactivate FoodService
    
    %% Calculate nutrition for logged quantity (1.9.2.c)
    NutritionService->>NutritionService: scaleNutritionToQuantity(nutritionDataDTO, quantity, servingSize)
    Note over NutritionService: Scale macros and micros<br/>based on actual quantity consumed
    
    %% Save meal entry (1.9.1.b)
    NutritionService->>Database: insertMealEntry(userId, date, mealCategory, foodItemId, quantity, timestamp)
    activate Database
    Note over Database: Store: food reference,<br/>quantity, serving, timestamp (1.9.1.c)
    Database-->>NutritionService: entrySaved
    deactivate Database
    
    %% Recalculate daily totals (1.9.2)
    NutritionService->>NutritionService: recalculateDailyTotals(userId, date)
    Note over NutritionService: Sum all meal entries<br/>for the day
    
    %% Check for threshold warnings (1.9.3.4)
    NutritionService->>NutritionService: checkMicronutrientThresholds(newTotals, targets)
    Note over NutritionService: Identify any micronutrients<br/>exceeding safe thresholds
    
    %% Update visualization data (1.9.4.2, 1.9.6.2)
    NutritionService->>NutritionService: updateVisualizationData(newTotals, targets)
    Note over NutritionService: Real-time update of:<br/>- Progress bars<br/>- Color indicators (1.9.4.2)<br/>- Warning flags
    
    NutritionService-->>NutritionController: mealEntryAddedDTO
    Note over NutritionService,NutritionController: Includes: updated totals,<br/>warnings, visual indicators
    deactivate NutritionService
    
    NutritionController-->>Frontend: successResponse
    deactivate NutritionController
    Frontend->>Frontend: updateVisualsRealTime()
    Note over Frontend: Update charts and indicators<br/>immediately (1.9.6.2)
    Frontend-->>User: Display Updated Tracking
    Note over Frontend,User: Shows:<br/>- New meal entry<br/>- Updated daily totals<br/>- Threshold warnings (if any)
    deactivate Frontend
```

### Edit/Delete Meal Entry
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant Database
    
    User->>Frontend: Edit/Delete Meal Entry
    activate Frontend
    Note over User,Frontend: For current or previous days (1.9.6.1)
    Frontend->>NutritionController: updateMealEntry(userId, entryId, action, newData)
    activate NutritionController
    Note over Frontend,NutritionController: action: "edit" or "delete"
    
    NutritionController->>NutritionService: processMealEntryUpdate(userId, entryId, action, newData)
    activate NutritionService
    
    alt action = "edit"
        NutritionService->>Database: updateMealEntry(entryId, quantity, servingSize)
        activate Database
        Database-->>NutritionService: updated
        deactivate Database
        
    else action = "delete"
        NutritionService->>Database: deleteMealEntry(entryId)
        activate Database
        Database-->>NutritionService: deleted
        deactivate Database
    end
    
    %% Recalculate daily totals (1.9.6.2)
    NutritionService->>NutritionService: recalculateDailyTotals(userId, date)
    
    %% Update visualization in real-time (1.9.6.2)
    NutritionService->>NutritionService: updateVisualizationData(newTotals, targets)
    
    NutritionService-->>NutritionController: entryUpdatedDTO
    deactivate NutritionService
    NutritionController-->>Frontend: successResponse
    deactivate NutritionController
    Frontend->>Frontend: updateVisualsRealTime()
    Frontend-->>User: Display Updated Tracking
    deactivate Frontend
```

### Set/Customize Nutrition Targets
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant Database
    
    User->>Frontend: Customize Nutrition Targets
    activate Frontend
    Note over User,Frontend: Review auto-generated targets<br/>and optionally modify (1.9.3.2)
    Frontend->>NutritionController: updateNutritionTargets(userId, customTargets)
    activate NutritionController
    
    NutritionController->>NutritionService: setCustomTargets(userId, customTargets)
    activate NutritionService
    
    %% Validate custom targets
    NutritionService->>NutritionService: validateTargets(customTargets)
    Note over NutritionService: Validate:<br/>- Values within reasonable ranges<br/>- Max safe thresholds respected (1.9.3.3)
    
    alt invalid targets
        NutritionService-->>NutritionController: validationError
        NutritionController-->>Frontend: errorResponse
        Frontend-->>User: Display Validation Error
    else valid targets
        NutritionService->>Database: updateNutritionTargets(userId, customTargets)
        activate Database
        Database-->>NutritionService: updated
        deactivate Database
        
        NutritionService-->>NutritionController: targetsUpdatedDTO
        deactivate NutritionService
        NutritionController-->>Frontend: successResponse
        deactivate NutritionController
        Frontend-->>User: Display Updated Targets
        Note over Frontend,User: All tracking visualizations<br/>now use custom targets
        deactivate Frontend
    end
```

### View Historical Nutrition Data
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant Database
    
    User->>Frontend: Navigate to Past Date
    activate Frontend
    Note over User,Frontend: User selects a previous date (1.9.5.2)
    Frontend->>NutritionController: getNutritionTrackingData(userId, pastDate)
    activate NutritionController
    NutritionController->>NutritionService: retrieveDailyTracking(userId, pastDate)
    activate NutritionService
    
    %% Get historical meal logs (1.9.5.1)
    NutritionService->>Database: queryMealLogs(userId, pastDate)
    activate Database
    Note over NutritionService,Database: Data persisted by date (1.9.5.1)
    Database-->>NutritionService: historicalMealLogsData
    deactivate Database
    
    %% Get targets used on that date
    NutritionService->>Database: getNutritionTargets(userId, effectiveDate=pastDate)
    activate Database
    Database-->>NutritionService: targetsData
    deactivate Database
    
    %% Calculate daily totals for that date
    NutritionService->>NutritionService: calculateDailyTotals(historicalMealLogsData)
    
    %% Prepare visualization
    NutritionService->>NutritionService: prepareVisualizationData(dailyTotals, targets)
    
    NutritionService-->>NutritionController: historicalTrackingDataDTO
    deactivate NutritionService
    NutritionController-->>Frontend: historicalTrackingResponse
    deactivate NutritionController
    Frontend-->>User: Display Historical Nutrition Data
    Note over Frontend,User: Shows past meal logs<br/>and nutrient summaries (1.9.5.2)<br/>Synced across devices (1.9.5.3)
    deactivate Frontend
```

### Propose Custom Food for Tracking
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant FoodController
    participant FoodService
    participant Database
    
    User->>Frontend: Search for Food Item
    activate Frontend
    Note over User,Frontend: User searches for food not in database
    Frontend->>NutritionController: searchFoodForTracking(searchTerm)
    activate NutritionController
    NutritionController->>FoodService: searchFoodDatabase(searchTerm)
    activate FoodService
    FoodService->>Database: query(searchTerm)
    activate Database
    Database-->>FoodService: noResults
    deactivate Database
    FoodService-->>NutritionController: foodNotFound
    deactivate FoodService
    NutritionController-->>Frontend: notFoundResponse
    deactivate NutritionController
    
    Frontend-->>User: Display "Food not found. Add custom food?"
    deactivate Frontend
    
    User->>Frontend: Propose Custom Food Item
    activate Frontend
    Note over User,Frontend: Follow submission workflow (1.9.7.2)
    Frontend->>FoodController: proposeNewFoodItem(foodItemData)
    activate FoodController
    Note over FoodController: Same workflow as 1.1.2.1<br/>requires moderator approval
    FoodController-->>Frontend: proposalSubmittedResponse
    deactivate FoodController
    Frontend-->>User: Display "Submitted for approval"
    Note over Frontend,User: User can track this food once<br/>moderator approves it
    deactivate Frontend
```

### Sync Nutrition Data Across Devices
```mermaid
sequenceDiagram
    participant MobileApp
    participant WebApp
    participant NutritionController
    participant NutritionService
    participant Database
    
    %% User adds entry on mobile
    MobileApp->>NutritionController: addMealEntry(userId, date, entryData)
    activate NutritionController
    NutritionController->>NutritionService: addMealEntry(userId, date, entryData)
    activate NutritionService
    NutritionService->>Database: insertMealEntry(entryData)
    activate Database
    Database-->>NutritionService: entrySaved
    deactivate Database
    NutritionService-->>NutritionController: entryAddedDTO
    deactivate NutritionService
    NutritionController-->>MobileApp: successResponse
    deactivate NutritionController
    
    %% User opens web app
    WebApp->>NutritionController: getNutritionTrackingData(userId, date)
    activate NutritionController
    NutritionController->>NutritionService: retrieveDailyTracking(userId, date)
    activate NutritionService
    NutritionService->>Database: queryMealLogs(userId, date)
    activate Database
    Note over NutritionService,Database: Synchronized data (1.9.5.3)
    Database-->>NutritionService: mealLogsData
    deactivate Database
    NutritionService-->>NutritionController: trackingDataDTO
    deactivate NutritionService
    NutritionController-->>WebApp: trackingResponse
    deactivate NutritionController
    
    Note over MobileApp,WebApp: Data consistency ensured<br/>across platforms (1.9.5.3)
```

### View Nutrition with Visual Indicators
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant NutritionController
    participant NutritionService
    participant Database
    
    User->>Frontend: View Daily Nutrition Summary
    activate Frontend
    Frontend->>NutritionController: getNutritionSummary(userId, date)
    activate NutritionController
    NutritionController->>NutritionService: generateNutritionSummary(userId, date)
    activate NutritionService
    
    %% Get totals and targets
    NutritionService->>Database: getDailyTotalsAndTargets(userId, date)
    activate Database
    Database-->>NutritionService: totalsAndTargets
    deactivate Database
    
    %% Prepare visualizations (1.9.4)
    NutritionService->>NutritionService: prepareVisualizations(totalsAndTargets)
    
    %% Circular progress charts for macros (1.9.4.1.a)
    NutritionService->>NutritionService: createMacroProgressCharts(macros, targets)
    Note over NutritionService: Create circular progress for:<br/>- Calories<br/>- Protein<br/>- Carbohydrates<br/>- Fats
    
    %% Horizontal bar indicators for micros (1.9.4.1.b)
    NutritionService->>NutritionService: createMicroBarIndicators(micros, targets)
    Note over NutritionService: Create bar charts for:<br/>- Vitamins (A, C, D, B12, etc.)<br/>- Minerals (Iron, Calcium, etc.)
    
    %% Daily nutrition summary card (1.9.4.1.c)
    NutritionService->>NutritionService: createSummaryCard(totalsAndTargets)
    
    %% Apply color-coded feedback (1.9.4.2)
    NutritionService->>NutritionService: applyColorCoding(visualizations, targets)
    Note over NutritionService: Color codes:<br/>Green: within recommended range<br/>Yellow: approaching bounds<br/>Red: exceeding safe threshold (1.9.3.4)
    
    %% Add tooltips with numeric values (1.9.4.3)
    NutritionService->>NutritionService: addTooltips(visualizations)
    Note over NutritionService: Tooltips show:<br/>- Numeric values (g/mg)<br/>- Percentage of daily target
    
    NutritionService-->>NutritionController: visualizationDTO
    deactivate NutritionService
    NutritionController-->>Frontend: visualizationResponse
    deactivate NutritionController
    Frontend-->>User: Display Interactive Visualizations
    Note over Frontend,User: Shows:<br/>- Circular progress (macros)<br/>- Horizontal bars (micros)<br/>- Color-coded indicators<br/>- Summary card<br/>- Hover tooltips with values
    deactivate Frontend
```