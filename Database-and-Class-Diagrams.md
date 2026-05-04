# Database and Class Diagrams

This page documents the backend database structure and the main Kotlin/Spring Boot class relationships used in the NourishWell / GoodFood backend.

The diagrams are based on the current backend Entity classes and Controller routes. The relationships shown in the database diagram represent the logical application relationships between tables. Some relationships are stored using string IDs or emails rather than explicit JPA `@ManyToOne` mappings.

---

## 1. Database Diagram / ER Diagram

The database diagram shows the main backend tables, their key fields, and the relationships between users, diaries, recipes, plans, appointments, messages, notifications, and nutrition data.

```mermaid
erDiagram
    USERS {
        string id PK
        string name
        string email
        string password_hash
        string role
        string licence
        string pro_id
        double height
        double weight
        int age
        int target_kcal
        string goal
    }

    DIARY_ENTRIES {
        long id PK
        string user_email
        string food_name
        string quantity
        double servings
        string meal_type
        date diary_date
        int kcal
        double protein
        double carbs
        double fat
        double sugar
    }

    EXERCISE_LOG {
        long id PK
        string user_id
        date date
        string activity
        int duration
        int kcal
        datetime created_at
    }

    RECIPES {
        long id PK
        string name
        string emoji
        string tag
        int kcal
        string cost
        int time_min
        string ingredients
        string steps
    }

    FAVOURITES {
        string user_id PK
        long recipe_id PK
    }

    RATINGS {
        string user_id PK
        long recipe_id PK
        int score
    }

    COMMENTS {
        long id PK
        string user_id
        long recipe_id
        string text
        datetime created_at
    }

    CLIENT_PLANS {
        long id PK
        string pro_id
        string client_id
        string plan_type
        string days_json
        int target_kcal
        int target_protein
        int target_carbs_pct
        int target_fat_pct
        string notes
        datetime updated_at
    }

    APPOINTMENTS {
        long id PK
        string pro_id
        string client_id
        date date
        time time
        string type
        string status
        datetime created_at
    }

    MESSAGES {
        long id PK
        string sender_id
        string receiver_id
        string text
        int is_read
        datetime created_at
    }

    NOTIFICATIONS {
        long id PK
        string user_id
        string notification_type
        string title
        string message
        string related_id
        int is_read
        datetime created_at
    }

    FOOD_NUTRITION {
        long id PK
        string food_name
        double calories
        double protein
        double sugar
    }

    NUTRITION_GUIDES {
        long id PK
        string nutrient
        double daily_target
        string unit
    }

    USERS ||--o{ USERS : professional_clients

    USERS ||--o{ DIARY_ENTRIES : records
    USERS ||--o{ EXERCISE_LOG : logs

    USERS ||--o{ FAVOURITES : saves
    USERS ||--o{ RATINGS : gives
    USERS ||--o{ COMMENTS : writes

    RECIPES ||--o{ FAVOURITES : favourited_by
    RECIPES ||--o{ RATINGS : rated_by
    RECIPES ||--o{ COMMENTS : commented_on

    USERS ||--o{ CLIENT_PLANS : professional_creates
    USERS ||--o{ CLIENT_PLANS : client_receives

    USERS ||--o{ APPOINTMENTS : professional_has
    USERS ||--o{ APPOINTMENTS : client_has

    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ MESSAGES : receives

    USERS ||--o{ NOTIFICATIONS : receives

    FOOD_NUTRITION ||--o{ DIARY_ENTRIES : nutrition_lookup
```

### Database Diagram Explanation

The `USERS` table is the central table in the backend. It stores both subscribers and health professionals. The `role` field separates subscribers from health professionals, and the `pro_id` field links a subscriber to their assigned professional.

The diary and exercise tables store health tracking data for users. The recipe-related tables store recipes, favourites, comments, and ratings. Plans and appointments support the professional-client relationship. Messages and notifications support communication and system updates. The nutrition tables store food nutrition data and target guide values used by the nutrition summary, feedback, trends, and daily status features.

The application uses logical relationships such as `user_id`, `user_email`, `pro_id`, `client_id`, `sender_id`, and `receiver_id` to connect records across tables.

---

## 2. Class Diagram / Kotlin Backend Class Diagram

The class diagram shows the main Kotlin/Spring Boot backend classes and how controllers, services, repositories, stores, authentication, and notification components depend on each other.

```mermaid
classDiagram
    class AuthController {
        +apiRegister(request)
        +apiLogin(request)
        +me(authentication)
        +updateProfile(authentication, request)
    }

    class AuthService {
        +register(request)
        +login(request)
        +findCurrentUser(email)
    }

    class JwtService {
        +generateToken(user)
        +extractUsername(token)
        +isTokenValid(token)
    }

    class JwtAuthenticationFilter {
        +doFilterInternal(request, response, chain)
    }

    class User {
        +id
        +name
        +email
        +role
        +licence
        +proId
        +height
        +weight
        +age
        +targetKcal
        +goal
    }

    class UserStore {
        <<interface>>
        +findByEmail(email)
        +findById(id)
        +findAll()
        +save(user)
    }

    class UserDatabaseRepository {
        +findByEmail(email)
        +findById(id)
        +findAll()
        +save(user)
    }

    class ApiClientsController {
        +getClients(authentication)
        +bindClient(authentication, request)
        +unbindClient(authentication, id)
        +selfUnbind(authentication)
    }

    class ApiClientDiaryController {
        +getClientDiary(authentication, id, from, to)
    }

    class ApiDiaryController {
        +getDiaryEntries(authentication)
        +createDiaryEntry(authentication, request)
        +deleteDiaryEntry(authentication, id)
    }

    class DiaryController {
        +createDiaryEntry(authentication, request)
        +getDiaryEntries(authentication)
        +updateDiaryEntry(authentication, id, request)
        +deleteDiaryEntry(authentication, id)
    }

    class DiaryStore {
        <<interface>>
        +save(entry)
        +update(entry)
        +findByUserEmail(email)
        +findByUserEmailAndDate(email, date)
        +findById(id)
        +delete(entry)
    }

    class ApiExerciseController {
        +getExercise(authentication)
        +createExercise(authentication, request)
        +deleteExercise(authentication, id)
    }

    class NutritionController {
        +getAllNutritionGuides()
        +getAllFoodNutrition(name)
        +getFoodSuggestions(name)
        +getMyNutritionSummary(authentication, date)
        +getMyNutritionFeedback(authentication, days)
        +getMyNutritionTrends(authentication, days)
        +getDailyNutritionStatus(authentication, date)
        +getTodayNutritionStatus(authentication)
    }

    class NutritionService {
        +getAllNutritionGuides()
        +getAllFoodNutrition(name)
        +getFoodSuggestions(name)
        +getMyNutritionSummary(authentication, date)
        +getMyNutritionFeedback(authentication, days)
        +getMyNutritionTrends(authentication, days)
        +getDailyNutritionStatus(authentication, date)
    }

    class FoodNutritionStore {
        <<interface>>
        +findByFoodName(foodName)
        +findAll()
        +searchByFoodName(name)
        +suggestFoodNames(name)
        +save(foodNutrition)
        +count()
    }

    class NutritionGuideStore {
        <<interface>>
        +findByNutrient(nutrient)
        +findAll()
        +save(guide)
        +count()
    }

    class ApiRecipeController {
        +getRecipes()
        +searchRecipes(query)
        +createRecipe(request)
    }

    class RecipeJpaRepository {
        +findById(id)
        +findAll()
        +save(recipe)
    }

    class ApiFavouritesController {
        +getFavourites(authentication)
        +addFavourite(authentication, request)
        +removeFavourite(authentication, recipeId)
    }

    class ApiCommentsController {
        +getComments(recipeId)
        +addComment(authentication, request)
    }

    class ApiRatingsController {
        +upsertRating(authentication, request)
    }

    class ApiPlansController {
        +getPlan(authentication, clientId)
        +savePlan(authentication, clientId, request)
        +deletePlan(authentication, planId)
    }

    class ApiAppointmentsController {
        +getAppointments(authentication)
        +createAppointment(authentication, request)
    }

    class ApiMessagesController {
        +getConversation(authentication, clientId)
        +sendMessage(authentication, request)
    }

    class ApiNotificationsController {
        +getNotifications(authentication, unreadOnly)
        +getUnreadCount(authentication)
        +markAsRead(authentication, notificationId)
        +markAllAsRead(authentication)
        +deleteNotification(authentication, notificationId)
    }

    class NotificationPublisher {
        +publishMessage(...)
        +publishUserUnbound(...)
        +publishPlanUpdated(...)
        +publishPlanDeleted(...)
    }

    class GlobalExceptionHandler {
        +handleResponseStatusException(exception, request)
        +handleValidationException(exception, request)
    }

    class HealthController {
        +health()
    }

    AuthController --> AuthService
    AuthController --> JwtService
    JwtAuthenticationFilter --> JwtService
    AuthService --> UserStore
    UserDatabaseRepository ..|> UserStore
    UserStore --> User

    ApiClientsController --> UserStore
    ApiClientsController --> DiaryStore
    ApiClientsController --> NotificationPublisher

    ApiClientDiaryController --> UserStore
    ApiClientDiaryController --> DiaryStore
    ApiClientDiaryController --> FoodNutritionStore

    ApiDiaryController --> DiaryStore
    DiaryController --> DiaryStore

    ApiExerciseController --> UserStore

    NutritionController --> NutritionService
    NutritionService --> DiaryStore
    NutritionService --> FoodNutritionStore
    NutritionService --> NutritionGuideStore

    ApiRecipeController --> RecipeJpaRepository

    ApiFavouritesController --> UserStore
    ApiFavouritesController --> RecipeJpaRepository

    ApiCommentsController --> UserStore
    ApiCommentsController --> RecipeJpaRepository

    ApiRatingsController --> UserStore
    ApiRatingsController --> RecipeJpaRepository

    ApiPlansController --> UserStore
    ApiPlansController --> NotificationPublisher

    ApiAppointmentsController --> UserStore

    ApiMessagesController --> UserStore
    ApiMessagesController --> NotificationPublisher

    ApiNotificationsController --> UserStore
```

### Class Diagram Explanation

The backend follows a layered Spring Boot structure.

- Controllers receive HTTP requests and return API responses.
- Services contain business logic. The clearest example is `NutritionService`, which calculates nutrition summaries, feedback, trends, and daily status.
- Stores and repositories handle database access.
- Authentication is handled by `AuthController`, `AuthService`, `JwtService`, and `JwtAuthenticationFilter`.
- Client-professional features are handled through clients, client diary, plans, appointments, messages, and notifications controllers.
- Recipe interaction features are handled through recipes, favourites, comments, and ratings controllers.
- `NotificationPublisher` is used to publish user-facing events such as messages, plan updates, deleted plans, and unbind notifications.
- `GlobalExceptionHandler` standardises API error responses.

This structure separates API routing, business logic, data access, authentication, and notification responsibilities.