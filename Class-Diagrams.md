# Class Diagrams
```mermaid
classDiagram

%% ========================================
%% USER & PROFILE CLASSES
%% ========================================

class User {
    - userId: String
    - username: String
    - passwordHash: String
    - email: String
    - fullName: String
    - dateOfBirth: Date
    - profilePicture: String
    - bio: String
    - createdAt: Date
    - isActive: Boolean
    - isVerified: Boolean
    - status: UserStatus
    - userAllergies: List~Allergen~
    - customAllergens: List~String~
    - shoppingList: List~ShoppingListItem~
    - likedPosts: List~String~
    - likedRecipes: List~String~
    - professionTags: List~ProfessionTag~
    - certificates: List~Certificate~
    - impactMetrics: ImpactMetrics
    - privacySettings: PrivacySettings
    - following: List~String~
    - followers: List~String~
    - followingCount: int
    - followerCount: int
    - badges: List~Badge~
    - nutritionProfile: NutritionProfile
    
    + register(username, email, password): Boolean
    + verifyEmail(token): Boolean
    + login(username, password): Boolean
    + logout(): void
    + updateProfile(fullName, bio): void
    + uploadProfilePhoto(photo): Boolean
    + removeProfilePhoto(): void
    + changePassword(oldPassword, newPassword): Boolean
    + resetPassword(email): Boolean
    + deleteAccount(): Boolean
    + addAllergen(allergen): void
    + removeAllergen(allergen): void
    + addCustomAllergen(allergen): void
    + removeCustomAllergen(allergen): void
    + addToShoppingList(item): void
    + removeFromShoppingList(itemId): void
    + likePost(postId): void
    + unlikePost(postId): void
    + likeRecipe(recipeId): void
    + unlikeRecipe(recipeId): void
    + addProfessionTag(tag, certificate): void
    + removeProfessionTag(tagId): void
    + reportUser(userId, reason, description): void
    + reportPost(postId, reason, description): void
    + getPublicProfile(): UserProfileDTO
    + getModerationHistory(): List~ModerationAction~
    + getImpactMetrics(): ImpactMetrics
    + toggleMetricVisibility(metric, isVisible): void
    + follow(userId): void
    + unfollow(userId): void
    + getFollowing(): List~UserProfileDTO~
    + getFollowers(): List~UserProfileDTO~
    + updateNutritionProfile(profile): void
}

class UserStatus {
    <<enumeration>>
    ACTIVE
    PENDING_VERIFICATION
    SUSPENDED
    BANNED
}

class ImpactMetrics {
    - totalRecipes: int
    - totalPosts: int
    - totalLikesReceived: int
    - totalSharesReceived: int
    - helpedCount: int
    - lastUpdated: Date
    - visibilitySettings: Map~String, Boolean~
    
    + updateMetrics(): void
    + updateHelpedCount(): void
    + getVisibleMetrics(): Map~String, Object~
    + getPublicMetrics(): Map~String, int~
    + setMetricVisibility(metric, isVisible): void
    + calculateImpactBadge(): String
}

class PrivacySettings {
    - showEmail: Boolean
    - showHomeAddress: Boolean
    - showCity: Boolean
    - showPostalCode: Boolean
    - allowAnonymousPosting: Boolean
    
    + updateSettings(settings): void
    + getPublicFields(): List~String~
}

class NutritionProfile {
    - ageRange: String
    - sex: String
    - isPregnant: Boolean
    - isLactating: Boolean
    - height: float
    - weight: float
    - activityLevel: ActivityLevel
    - isPrivate: Boolean
    
    + NutritionProfile()
    + getTailoredDV(micronutrient): float
    + getGeneralAdultDV(micronutrient): float
    + updateProfile(fields): void
}

class ActivityLevel {
    <<enumeration>>
    SEDENTARY
    LIGHT
    MODERATE
    ACTIVE
    VERY_ACTIVE
}

class Badge {
    - badgeId: String
    - badgeType: BadgeType
    - title: String
    - description: String
    - iconUrl: String
    - earnedAt: Date
    - criteria: String
    
    + Badge(badgeType, userId)
    + display(): BadgeDisplay
}

class BadgeType {
    <<enumeration>>
    HELPFUL_CONTRIBUTOR
    RECIPE_MASTER
    COMMUNITY_BUILDER
    TOP_MEAL_PLANNER
}

class ProfessionTag {
    - tagId: String
    - tagType: String
    - isVerified: Boolean
    - certificateUrl: String
    - uploadedAt: Date
    - verifiedAt: Date
    - verifiedBy: String
    
    + verify(moderatorId): void
    + reject(moderatorId, reason): void
}

class Certificate {
    - certificateId: String
    - userId: String
    - fileUrl: String
    - status: CertificateStatus
    - uploadedAt: Date
    - reviewedAt: Date
    - reviewedBy: String
    - rejectionReason: String
}

class CertificateStatus {
    <<enumeration>>
    PENDING
    VERIFIED
    REJECTED
}

class ShoppingListItem {
    - itemId: String
    - foodItemId: String
    - quantity: float
    - unit: String
    - addedAt: Date
    
    + updateQuantity(quantity): void
}

%% ========================================
%% NUTRITION TRACKING CLASSES (NEW - 1.9)
%% ========================================

class NutritionTracker {
    - userId: String
    - currentDate: Date
    - meals: Map~MealType, List~FoodLog~~
    - dailyTargets: NutritionTargets
    - personalizedDV: Map~String, float~
    
    + NutritionTracker(userId)
    + logMeal(mealType, foodItem, quantity, servingSize): void
    + getDailyTotals(date): NutritionSummary
    + getMealBreakdown(date, mealType): MacronutrientData
    + getHistoricalData(startDate, endDate): List~NutritionSummary~
    + setPersonalizedTargets(height, weight, activityLevel): void
    + editMealEntry(entryId, quantity): void
    + deleteMealEntry(entryId): void
    + navigateToDate(date): void
}

class MealType {
    <<enumeration>>
    BREAKFAST
    LUNCH
    DINNER
    SNACKS
}

class FoodLog {
    - logId: String
    - foodItemId: String
    - userId: String
    - mealType: MealType
    - quantity: float
    - servingSize: float
    - logDate: Date
    - timestamp: Date
    - macros: MacronutrientData
    - micros: Map~String, float~
    
    + FoodLog(userId, foodItemId, mealType, quantity)
    + calculateNutrients(): NutrientData
    + scaleToQuantity(): void
}

class NutritionTargets {
    - dailyCalories: float
    - dailyProtein: float
    - dailyFat: float
    - dailyCarbs: float
    - micronutrientTargets: Map~String, float~
    - safeThresholds: Map~String, float~
    - tolerancePercentage: float
    
    + NutritionTargets()
    + calculateFromProfile(height, weight, activity): void
    + isWithinTarget(actual, target): boolean
    + exceedsThreshold(nutrient, amount): boolean
    + getThresholdWarning(nutrient): String
}

class NutritionSummary {
    - date: Date
    - totalMacros: MacronutrientData
    - totalMicros: Map~String, float~
    - mealBreakdown: Map~MealType, MacronutrientData~
    - targetComparison: Map~String, ComparisonStatus~
    - warnings: List~String~
    - userId: String
    
    + NutritionSummary(userId, date)
    + getProgress(): Map~String, float~
    + hasWarnings(): boolean
    + getColorCodedFeedback(nutrient): String
    + getDailyDeviation(): float
}

class ComparisonStatus {
    <<enumeration>>
    BELOW_TARGET
    WITHIN_TARGET
    ABOVE_TARGET
    EXCEEDS_THRESHOLD
}

%% ========================================
%% MODERATION CLASSES
%% ========================================

class Moderator {
    - moderatorId: String
    - role: ModeratorRole
    - assignedSections: List~String~
    
    + reviewReport(reportId): ReportDetails
    + removePost(postId, reason): Boolean
    + warnUser(userId, reason): void
    + suspendUser(userId, duration, reason): Boolean
    + banUser(userId, reason): Boolean
    + reviewFoodSubmission(submissionId): FoodSubmission
    + approveFoodSubmission(submissionId): Boolean
    + rejectFoodSubmission(submissionId, reason): Boolean
    + setPriceOnApproval(submissionId, basePrice, priceUnit): void
    + verifyCertificate(certificateId): Boolean
    + rejectCertificate(certificateId, reason): Boolean
    + reviewAppeal(appealId): AppealDetails
    + approveAppeal(appealId, justification): Boolean
    + rejectAppeal(appealId, justification): Boolean
    + getModerationHistory(): List~ModerationHistory~
}

class ModeratorRole {
    <<enumeration>>
    GENERAL_ADMINISTRATOR
    SYSTEM_ADMINISTRATOR
    CONTENT_ADMINISTRATOR
    DATA_ADMINISTRATOR
    COMMUNITY_MODERATOR
}

class ModerationHistory {
    - historyId: String
    - moderatorId: String
    - targetType: String
    - targetId: String
    - actionType: ModerationAction
    - reason: String
    - timestamp: Date
    - slaCompliant: Boolean
    
    + getDetails(): Map~String, Object~
}

class ModerationAction {
    <<enumeration>>
    WARNING
    POST_REMOVAL
    USER_SUSPENSION
    USER_BAN
    CERTIFICATE_APPROVED
    CERTIFICATE_REJECTED
    FOOD_APPROVED
    FOOD_REJECTED
    APPEAL_APPROVED
    APPEAL_REJECTED
    FLAG_REMOVED
    PRICE_SET
    PRICE_OVERRIDE
}

class Report {
    - reportId: String
    - reportType: ReportType
    - targetId: String
    - reportingUserId: String
    - reason: ReportReason
    - description: String
    - status: ReportStatus
    - timestamp: Date
    - acknowledgedAt: Date
    - triagedAt: Date
    - resolvedAt: Date
    - resolution: String
    
    + acknowledge(): void
    + triage(moderatorId): void
    + resolve(resolution, moderatorId): void
}

class ReportType {
    <<enumeration>>
    POST_REPORT
    USER_REPORT
    COMMENT_REPORT
}

class ReportReason {
    <<enumeration>>
    SPAM
    MISINFORMATION
    INAPPROPRIATE_CONTENT
    INVALID_CERTIFICATE
    MISLEADING_INFORMATION
}

class ReportStatus {
    <<enumeration>>
    PENDING
    ACKNOWLEDGED
    TRIAGED
    IN_REVIEW
    RESOLVED
}

class Appeal {
    - appealId: String
    - userId: String
    - postId: String
    - originalFlagReason: String
    - appealReason: String
    - status: AppealStatus
    - submittedAt: Date
    - resolvedAt: Date
    - resolvedBy: String
    - resolution: String
    
    + submit(): Boolean
    + approve(moderatorId, justification): void
    + reject(moderatorId, justification): void
}

class AppealStatus {
    <<enumeration>>
    PENDING
    ACCEPTED
    REJECTED
}

%% ========================================
%% FORUM CLASSES
%% ========================================

class Forum {
    - posts: List~Post~
    
    + addPost(post): void
    + removePost(postId): void
    + getPosts(): List~Post~
    + filterPostsByTag(tag): List~Post~
    + sortPostsByRating(): List~Post~
    + sortPostsByNewest(): List~Post~
    + sortPostsByTopWeek(): List~Post~
    + sortPostsByTopWeekHelped(): List~Post~
    + sortPostsByAllTimeLikes(): List~Post~
    + getTopPostsThisWeek(): List~Post~
}

class Post {
    - postId: String
    - authorId: String
    - content: String
    - tags: List~PostTag~
    - postType: PostType
    - creationDate: Date
    - lastModifiedAt: Date
    - likes: List~String~
    - comments: List~Comment~
    - helpedCount: int
    - helpedByUsers: List~String~
    - rating: float
    - isAnonymous: Boolean
    - status: PostStatus
    - flagReason: String
    - flaggedAt: Date
    
    + editTags(newTags): void
    + like(userId): void
    + unlike(userId): void
    + addComment(comment): void
    + markAsHelpful(userId): void
    + canMarkAsHelpful(userId): boolean
    + share(): String
    + report(userId, reason, description): void
    + flag(reason): void
    + removeFlag(): void
    + remove(reason): void
}

class PostType {
    <<enumeration>>
    DIETARY_TIP
    RECIPE
    MEAL_PLAN
}

class PostTag {
    <<enumeration>>
    DIETARY_TIP
    RECIPE
    MEAL_PLAN
}

class PostStatus {
    <<enumeration>>
    PUBLISHED
    FLAGGED
    REMOVED
}

class Comment {
    - commentId: String
    - postId: String
    - userId: String
    - content: String
    - creationDate: Date
    - isAnonymous: Boolean
    - status: CommentStatus
    - flagReason: String
    
    + flag(reason): void
    + remove(reason): void
}

class CommentStatus {
    <<enumeration>>
    PUBLISHED
    FLAGGED
    REMOVED
}

%% ========================================
%% PERSONALIZED FEED CLASSES (NEW - 1.4.19)
%% ========================================

class PersonalizedFeed {
    - userId: String
    - posts: List~Post~
    - lastUpdated: Date
    - cacheTimeout: int
    
    + PersonalizedFeed(userId)
    + generateFeed(userId): List~Post~
    + updateOnFollow(followedUserId): void
    + updateOnLike(postId, likerId): void
    + removeDuplicates(): void
    + refresh(): void
}

class FeedAlgorithm {
    + getFollowedUsersPosts(userId): List~Post~
    + getPostsLikedByFollowed(userId): List~Post~
    + mergeLists(list1, list2): List~Post~
    + deduplicate(posts): List~Post~
    + sortByRecency(): List~Post~
    + applyFilters(posts, filters): List~Post~
}

%% ========================================
%% SHARED ENUMS
%% ========================================

class Allergen {
    <<enumeration>>
    GLUTEN
    LACTOSE
    PEANUTS
    SOY
    SHELLFISH
    EGGS
    TREE_NUTS
    SESAME
    FISH
    SULFITES
    ARTIFICIAL_COLORANTS
    PRESERVATIVES
}

%% ========================================
%% RELATIONSHIPS - USER MODULE
%% ========================================

User <|-- Moderator
User "1" *-- "1" ImpactMetrics
User "1" *-- "1" PrivacySettings
User "1" *-- "0..1" NutritionProfile
User "1" *-- "0..1" NutritionTracker
User "1" *-- "*" Allergen
User "1" *-- "*" ShoppingListItem
User "1" *-- "*" ProfessionTag
User "1" *-- "*" Certificate
User "1" *-- "*" Badge
Moderator "1" *-- "*" ModerationHistory
Moderator "1" -- "*" Report
Moderator "1" -- "*" Appeal
User "1" -- "*" Report
User "1" -- "*" Appeal
Report "1" --> "1" Post
Appeal "1" --> "1" Post
Forum "1" --> "*" Post
Post "1" --> "*" Comment
User "1" -- "*" Post
User "1" -- "*" Comment
NutritionProfile "1" -- "1" ActivityLevel
Badge "1" -- "1" BadgeType

%% RELATIONSHIPS - NUTRITION TRACKING
NutritionTracker "1" *-- "*" FoodLog
NutritionTracker "1" -- "1" NutritionTargets
FoodLog "*" -- "1" MealType
NutritionSummary "1" -- "1" NutritionTargets
NutritionSummary "1" -- "*" ComparisonStatus

%% RELATIONSHIPS - PERSONALIZED FEED
PersonalizedFeed "1" -- "1" FeedAlgorithm
PersonalizedFeed "1" --> "*" Post
User "1" -- "0..1" PersonalizedFeed
```
```mermaid

classDiagram

%% ========================================
%% FOOD DATABASE CLASSES (UPDATED)
%% ========================================

class FoodEntry {
    - foodId: String
    - name: String
    - category: FoodCategory
    - servingSize: float
    - servingSizeLabel: String
    - servingSizeUnit: String
    - macronutrients: MacronutrientData
    - micronutrients: Map~String, Micronutrient~
    - allergens: Set~Allergen~
    - dietaryOptions: Set~DietaryOption~
    - nutritionScore: float
    - imageUrl: String
    - status: FoodStatus
    - submittedBy: String
    - submittedAt: Date
    - approvedBy: String
    - approvedAt: Date
    - basePrice: float
    - priceUnit: PriceUnit
    - priceCategory: PriceCategory
    - priceCategoryOverride: Boolean
    - priceCategoryOverrideReason: String
    - priceLastUpdated: Date
    - priceUpdatedBy: String
    - auditLog: List~PriceAuditEntry~
    
    + FoodEntry(name, category)
    + calculateNutritionScore(): float
    + updateNutritionalInfo(macros, micronutrients): void
    + updateServingSize(servingSize, unit, label): void
    + getMacrosPerServing(): MacronutrientData
    + getMicrosPerServing(): Map~String, Micronutrient~
    + getMacrosPer100g(): MacronutrientData
    + getMicrosPer100g(): Map~String, Micronutrient~
    + addAllergen(allergen): void
    + removeAllergen(allergen): void
    + addDietaryOption(option): void
    + removeDietaryOption(option): void
    + isDietCompatible(dietType): boolean
    + getAllCompatibleDiets(): Set~DietaryOption~
    + isAllergenFree(allergen): boolean
    + updatePrice(price, priceUnit, moderatorId): void
    + setPriceCategory(category): void
    + overridePriceCategory(category, reason, moderatorId): void
    + getCurrentPrice(): float
    + approve(moderatorId): void
    + reject(moderatorId, reason): void
    + getFullDetails(): Map~String, Object~
    + getScoreReference(): NutritionScoreReference
    + compareWith(otherFoodIds): ComparisonChart
}

class PriceUnit {
    <<enumeration>>
    PER_100G
    PER_UNIT
}

class PriceCategory {
    <<enumeration>>
    LOW
    MEDIUM
    HIGH
}

class PriceAuditEntry {
    - entryId: String
    - foodId: String
    - timestamp: Date
    - actor: String
    - actionType: PriceActionType
    - oldValue: float
    - newValue: float
    - oldCategory: PriceCategory
    - newCategory: PriceCategory
    - reason: String
    
    + PriceAuditEntry(foodId, actor, actionType)
    + getDetails(): Map~String, Object~
}

class PriceActionType {
    <<enumeration>>
    PRICE_CREATED
    PRICE_UPDATED
    CATEGORY_AUTO_ASSIGNED
    CATEGORY_OVERRIDDEN
    CATEGORY_RECALCULATED
}

class Micronutrient {
    - name: String
    - amountPer100g: float
    - amountPerServing: float
    - unit: String
    - dailyValue: float
    - coverage: float
    - helpTooltip: String
    - isTailored: Boolean
    
    + Micronutrient(name, amount, unit)
    + calculateCoverage(userDV): float
    + getTailoredDV(nutritionProfile): float
    + getGeneralAdultDV(): float
    + formatDisplay(): String
}

class ComparisonChart {
    - foodItems: List~FoodEntry~
    - axes: List~String~
    - dataPoints: Map~String, List~float~~
    - legend: Map~String, String~
    - basis: ComparisonBasis
    
    + ComparisonChart(foodItems)
    + generateSpiderChart(): ChartData
    + toggleBasis(basis): void
    + getMinAxes(): List~String~
}

class ComparisonBasis {
    <<enumeration>>
    PER_100G
    PER_SERVING
}

class FoodCategory {
    <<enumeration>>
    FRUIT
    VEGETABLE
    DAIRY
    MEAT
    GRAIN
    LEGUME
    NUT
    SEAFOOD
    BEVERAGE
    CONDIMENT
    OIL
    SWEETENER
    OTHER
}

class FoodStatus {
    <<enumeration>>
    PENDING
    APPROVED
    REJECTED
    ACTIVE
    INACTIVE
}

class DietaryOption {
    <<enumeration>>
    LOW_FAT
    HIGH_PROTEIN
    VEGETARIAN
    VEGAN
    CELIAC_FRIENDLY
    GLUTEN_FREE
    LACTOSE_FREE
}

class Allergen {
    <<enumeration>>
    GLUTEN
    LACTOSE
    PEANUTS
    SOY
    SHELLFISH
    EGGS
    TREE_NUTS
    SESAME
    FISH
    SULFITES
    ARTIFICIAL_COLORANTS
    PRESERVATIVES
}

class MacronutrientData {
    - calories: float
    - protein: float
    - fat: float
    - carbohydrates: float
    - sugars: float
    
    + MacronutrientData(calories, protein, fat, carbs)
    + setSugars(sugars): void
    + scaleToPortion(factor): MacronutrientData
    + toMap(): Map~String, float~
}

class NutritionScoreReference {
    - formula: String
    - proteinZ: float
    - carbQuality: float
    - nutrientBalance: float
    - dataSource: String
    - lastUpdated: Date
    
    + NutritionScoreReference(score, dataSource)
    + getFormula(): String
    + getFormulaExplanation(): String
    + getCalculationDetails(): Map~String, Object~
}

class FoodSubmission {
    - submissionId: String
    - submittedBy: String
    - foodData: FoodEntry
    - submittedAt: Date
    - status: SubmissionStatus
    - reviewedBy: String
    - reviewedAt: Date
    - rejectionReason: String
    
    + submit(): Boolean
    + approve(moderatorId): void
    + reject(moderatorId, reason): void
    + convertToFoodEntry(): FoodEntry
}

class SubmissionStatus {
    <<enumeration>>
    PENDING
    APPROVED
    REJECTED
}

class FoodCatalog {
    - foodItems: List~FoodEntry~
    - categorizedItems: Map~FoodCategory, List~FoodEntry~~
    - submissionQueue: List~FoodSubmission~
    - priceTertiles: Map~PriceUnit, PriceTertiles~
    
    + addFoodItem(item): void
    + removeFoodItem(foodId): void
    + submitNewFood(item, userId): FoodSubmission
    + approveSubmission(submissionId, moderatorId): void
    + rejectSubmission(submissionId, moderatorId, reason): void
    + getPendingSubmissions(): List~FoodSubmission~
    + searchByName(nameQuery): List~FoodEntry~
    + filterByNutritionScore(minScore, maxScore): List~FoodEntry~
    + filterByDietaryOption(option): List~FoodEntry~
    + filterByDietaryOptions(options): List~FoodEntry~
    + filterByAllergenFree(allergens): List~FoodEntry~
    + filterByCategory(category): List~FoodEntry~
    + filterByPriceCategory(category): List~FoodEntry~
    + getFoodItemById(foodId): FoodEntry
    + getAllFoodItems(): List~FoodEntry~
    + recalculatePriceCategories(): void
    + getPriceTertiles(priceUnit): PriceTertiles
}

class PriceTertiles {
    - priceUnit: PriceUnit
    - lowThreshold: float
    - mediumThreshold: float
    - highThreshold: float
    - lastCalculated: Date
    - sampleSize: int
    
    + PriceTertiles(priceUnit)
    + calculate(prices): void
    + getCategoryForPrice(price): PriceCategory
}

class PriceService {
    - cacheTimeout: int
    
    + updatePriceManually(foodId, price, priceUnit, moderatorId): void
    + getBudgetCategory(foodId): PriceCategory
    + logPriceChange(foodId, oldPrice, newPrice, actor): void
    + triggerTertileRecalculation(): void
}

%% ========================================
%% RELATIONSHIPS - FOOD DATABASE
%% ========================================

FoodCatalog "1" o-- "*" FoodEntry
FoodCatalog "1" o-- "*" FoodSubmission
FoodCatalog "1" -- "1" PriceService
FoodCatalog "1" *-- "*" PriceTertiles
FoodEntry "1" *-- "1" MacronutrientData
FoodEntry "1" *-- "1" NutritionScoreReference
FoodEntry "1" *-- "*" Micronutrient
FoodEntry "1" *-- "*" PriceAuditEntry
FoodEntry "1" o-- "*" Allergen
FoodEntry "1" o-- "*" DietaryOption
FoodEntry "1" -- "1" FoodCategory
FoodEntry "1" -- "1" FoodStatus
FoodEntry "1" -- "1" PriceUnit
FoodEntry "1" -- "1" PriceCategory
FoodSubmission "1" *-- "1" FoodEntry
FoodSubmission "1" -- "1" SubmissionStatus
ComparisonChart "*" -- "*" FoodEntry
ComparisonChart "1" -- "1" ComparisonBasis
PriceTertiles "1" -- "1" PriceUnit
PriceAuditEntry "1" -- "1" PriceActionType
```

```mermaid

classDiagram

%% ========================================
%% RECIPE & MEAL PLAN CLASSES
%% ========================================

class RecipeList {
    - recipes: List~Recipe~
    
    + RecipeList()
    + addRecipe(recipe): void
    + removeRecipe(recipeId): void
    + findRecipeById(recipeId): Recipe
    + findRecipeByName(name): Recipe
    + sortRecipesByPostDate(order): List~Recipe~
    + sortRecipesByLowestCost(): List~Recipe~
    + sortRecipesByHighestCost(): List~Recipe~
    + sortRecipesByNutritionScore(order): List~Recipe~
    + sortRecipesByCostToNutritionRatio(): List~Recipe~
    + sortRecipesByRanking(): List~Recipe~
    + filterRecipesByAllergens(allergens): List~Recipe~
    + filterRecipesByDietaryOptions(options): List~Recipe~
    + filterRecipesByMinNutritionScore(threshold): List~Recipe~
    + getAllRecipes(): List~Recipe~
}

class SortOrder {
    <<enumeration>>
    ASCENDING
    DESCENDING
}

class Recipe {
    - recipeId: String
    - authorId: String
    - postDate: Date
    - lastModifiedAt: Date
    - name: String
    - description: String
    - ingredients: List~RecipeIngredient~
    - instructions: List~String~
    - servingSize: int
    - prepTime: int
    - cookTime: int
    - totalTime: int
    - nutritionScore: float
    - totalFatContent: float
    - totalProteinContent: float
    - totalCarbohydrateContent: float
    - totalCalories: int
    - allergens: Set~Allergen~
    - dietaryOptions: Set~DietaryOption~
    - totalCost: float
    - budgetCategory: PriceCategory
    - perIngredientCosts: Map~String, float~
    - imageUrl: String
    - videoUrl: String
    - likes: int
    - rating: float
    
    + Recipe(name, authorId, ingredients, instructions)
    + calculateTotalTime(): int
    + calculateCost(): float
    + recalculateCost(): void
    + calculateCostToNutritionRatio(): float
    + calculateNutritionScore(): float
    + calculateTotalFatContent(): float
    + calculateTotalProteinContent(): float
    + calculateTotalCarbohydrateContent(): float
    + calculateTotalCalories(): int
    + changeServingSize(newServingSize): void
    + getAllergens(): Set~Allergen~
    + getDietaryOptions(): Set~DietaryOption~
    + getBudgetHint(): PriceCategory
    + addIngredient(ingredient): void
    + removeIngredient(ingredientId): void
    + updateIngredient(ingredientId, quantity): void
    + getNutritionAnalysis(): NutritionAnalysis
    + getCostBreakdown(): CostBreakdown
    + getFullDetails(): Map~String, Object~
}

class RecipeIngredient {
    - ingredientId: String
    - foodEntry: FoodEntry
    - quantity: float
    - unit: String
    - notes: String
    
    + RecipeIngredient(foodEntry, quantity, unit)
    + calculateCost(): float
    + calculateCalories(): float
    + calculateNutrients(): Map~String, float~
    + getFoodItemName(): String
    + getFoodItemId(): String
    + getCurrentPrice(): float
    + updateQuantity(quantity): void
}

class NutritionAnalysis {
    - totalMacros: MacronutrientData
    - totalMicros: Map~String, Micronutrient~
    - perServingMacros: MacronutrientData
    - perServingMicros: Map~String, Micronutrient~
    - nutritionScore: float
    - ingredientBreakdown: List~IngredientNutrition~
    
    + NutritionAnalysis(recipe)
    + getTotalMacros(): MacronutrientData
    + getPerServingMacros(): MacronutrientData
    + getTotalMicros(): Map~String, Micronutrient~
    + getPerServingMicros(): Map~String, Micronutrient~
    + getFullAnalysis(): Map~String, Object~
}

class IngredientNutrition {
    - ingredientName: String
    - foodItemId: String
    - quantity: float
    - unit: String
    - macros: MacronutrientData
    - micros: Map~String, Micronutrient~
    - nutritionScore: float
    
    + getNutritionalLink(): String
}

class CostBreakdown {
    - totalCost: float
    - budgetCategory: PriceCategory
    - perServingCost: float
    - ingredientCosts: List~IngredientCost~
    - lastUpdated: Date
    
    + CostBreakdown(recipe)
    + getTotalCost(): float
    + getBudgetCategory(): PriceCategory
    + getPerServingCost(): float
    + getIngredientCosts(): List~IngredientCost~
    + isStale(): boolean
}

class IngredientCost {
    - ingredientName: String
    - foodItemId: String
    - quantity: float
    - unit: String
    - pricePerUnit: float
    - totalCost: float
    - priceSource: String
    - priceTimestamp: Date
    
    + isPriceStale(): boolean
}

class MacronutrientData {
    - calories: float
    - protein: float
    - fat: float
    - carbohydrates: float
    - sugars: float
    
    + MacronutrientData(calories, protein, fat, carbs)
    + setSugars(sugars): void
    + scaleToPortion(factor): MacronutrientData
    + toMap(): Map~String, float~
}

class Allergen {
    <<enumeration>>
    GLUTEN
    LACTOSE
    PEANUTS
    SOY
    SHELLFISH
    EGGS
    TREE_NUTS
    SESAME
    FISH
    SULFITES
    ARTIFICIAL_COLORANTS
    PRESERVATIVES
}

class DietaryOption {
    <<enumeration>>
    LOW_FAT
    HIGH_PROTEIN
    VEGETARIAN
    VEGAN
    CELIAC_FRIENDLY
    GLUTEN_FREE
    LACTOSE_FREE
}

class PriceCategory {
    <<enumeration>>
    LOW
    MEDIUM
    HIGH
}

%% ========================================
%% MEAL PLAN CLASSES
%% ========================================

class MealPlan {
    - mealPlanId: String
    - name: String
    - userId: String
    - weekStartDate: Date
    - generationSeed: String
    - budgetAmount: float
    - budgetDuration: Frequency
    - dietaryOptions: Set~DietaryOption~
    - allergens: Set~Allergen~
    - mealSchedule: List~MealSchedule~
    - nutritionalSummary: NutritionalSummary
    - totalCost: float
    - isPublic: boolean
    - isSaved: boolean
    - savedAt: Date
    - sharedAsPostId: String
    - createdAt: Date
    
    + MealPlan(name, userId, weekStartDate)
    + setBudget(amount, duration): void
    + addAllergen(allergen): void
    + removeAllergen(allergen): void
    + addDietaryOption(option): void
    + removeDietaryOption(option): void
    + generatePlan(): void
    + calculateGenerationSeed(): String
    + selectRecipesDeterministically(compatibleRecipes, seed): List~Recipe~
    + meetsNutritionalTargets(): boolean
    + save(): void
    + shareAsPost(): String
    + calculateNutritionalSummary(): NutritionalSummary
    + calculateTotalCost(): float
    + recalculateCosts(): void
    + clone(newWeekStartDate): MealPlan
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

class Meal {
    - mealId: String
    - name: String
    - recipe: Recipe
    - servings: int
    - cost: float
    - nutritionScore: float
    
    + Meal(name, recipe, servings)
    + calculateCost(): float
    + calculateNutritionScore(): float
    + getMacros(): MacronutrientData
}

class MealSchedule {
    - scheduleId: String
    - day: WeekDay
    - meals: List~Meal~
    - dailyMacros: MacronutrientData
    - dailyCost: float
    
    + MealSchedule(day)
    + addMeal(meal): void
    + removeMeal(mealId): void
    + calculateDailyMacros(): MacronutrientData
    + calculateDailyCost(): float
}

class NutritionalSummary {
    - totalWeeklyMacros: MacronutrientData
    - averageDailyMacros: MacronutrientData
    - dailyBreakdown: Map~WeekDay, MacronutrientData~
    - targetMacros: MacronutrientData
    - deviationPercentage: float
    - isWithinTargets: boolean
    
    + NutritionalSummary(mealPlan)
    + meetsNutritionalTargets(): boolean
    + calculateDeviation(): float
    + getFullSummary(): Map~String, Object~
}

class NutritionalTargets {
    - dailyCalories: float
    - dailyProtein: float
    - dailyFat: float
    - dailyCarbs: float
    - tolerancePercentage: float
    
    + NutritionalTargets()
    + isWithinTarget(actual, target): boolean
    + calculateDeviation(actual, target): float
}

%% ========================================
%% RELATIONSHIPS - RECIPES & MEAL PLANS
%% ========================================

RecipeList "1" *-- "*" Recipe
Recipe "1" *-- "*" RecipeIngredient
RecipeIngredient "*" o-- "1" FoodEntry
Recipe "1" -- "1" NutritionAnalysis
Recipe "1" -- "1" CostBreakdown
NutritionAnalysis "1" *-- "*" IngredientNutrition
CostBreakdown "1" *-- "*" IngredientCost
Recipe "*" o-- "*" Allergen
Recipe "*" o-- "*" DietaryOption
Recipe "1" -- "1" PriceCategory
NutritionAnalysis "*" -- "1" MacronutrientData
IngredientNutrition "*" -- "1" MacronutrientData
CostBreakdown "1" -- "1" PriceCategory

MealPlan "1" *-- "*" MealSchedule
MealPlan "1" o-- "*" DietaryOption
MealPlan "1" o-- "*" Allergen
MealPlan "1" o-- "1" Frequency
MealPlan "1" -- "1" NutritionalSummary
NutritionalSummary "1" -- "1" NutritionalTargets
MealSchedule "*" o-- "1" WeekDay
MealSchedule "1" *-- "*" Meal
Meal "*" o-- "1" Recipe
MealSchedule "*" -- "1" MacronutrientData

Recipe <-- Meal
```