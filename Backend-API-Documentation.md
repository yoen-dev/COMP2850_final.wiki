# Backend API Handoff

**Good Food & Healthy Eating — Frontend Integration + Final Demo**

---

## 1. Scope and Current Status

The backend now supports subscriber and professional workflows with database persistence. Core modules completed: auth, diary, nutrition summary/feedback/trends/status, recipes, favourites, ratings, comments, exercise, clients, messages, and appointments.

This document is for frontend teammates to replace localStorage logic with fetch() calls and to support final demo preparation.

---

## 2. Environment and Startup

**Backend:** Spring Boot (Kotlin) + H2 Database  
**Port:** 8080  
**Frontend:** Port 3000

---

## 3. Demo Accounts

**Subscriber Account:**
- Email: `alice@example.com`
- Password: `Abcdef1!`
- Role: subscriber

**Professional Account:**
- Email: `dr.rivera@example.com`
- Password: `Abcdef1!`
- Role: professional

---

## 4. Authentication Flow

Recommended frontend flow: login → store token → call protected APIs with `Authorization: Bearer <token>`. Register is optional for the final demo because seed accounts already exist.

If protected endpoints suddenly return 401 or 403, re-login first and refresh the token.

---

## 5. API Summary by Module

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user info

### Diary & Exercise
- `GET /api/diary` - Get diary entries
- `POST /api/diary` - Add diary entry
- `DELETE /api/diary/{id}` - Delete diary entry
- `GET /api/exercise` - Get exercise records
- `POST /api/exercise` - Add exercise record
- `DELETE /api/exercise/{id}` - Delete exercise record

### Recipes
- `GET /api/recipes` - Get all recipes
- `GET /api/recipes/search?q=...` - Search recipes
- `POST /api/recipes` - Create new recipe
- `GET /api/favourites` - Get favourited recipes
- `POST /api/favourites` - Add favourite
- `DELETE /api/favourites/{recipeId}` - Remove favourite
- `POST /api/ratings` - Rate a recipe
- `GET /api/comments?recipeId=...` - Get recipe comments
- `POST /api/comments` - Add comment

### Professional Module
- `GET /api/clients` - Get client list
- `GET /api/clients/{id}/diary` - Get client diary & exercise
- `GET /api/messages/{clientId}` - Get conversation
- `POST /api/messages` - Send message
- `GET /api/appointments` - Get appointments
- `POST /api/appointments` - Create appointment
- `PATCH /api/appointments/{id}` - Update appointment status

---

## 6. Detailed Endpoint Handoff

### 6.1 POST /api/auth/register

**Purpose:** Create a user and return userId + token immediately.

**Request Body Example:**
```json
{
  "firstName": "Alice",
  "lastName": "Brown",
  "email": "alice@example.com",
  "password": "Abcdef1!",
  "role": "subscriber"
}
```

For professionals, send role as `"professional"` and include `licenceNo`.

**Response:**
```json
{
  "userId": "...",
  "token": "..."
}
```

If email already exists, backend returns 409.

---

### 6.2 POST /api/auth/login

**Request Body Example:**
```json
{
  "email": "alice@example.com",
  "password": "Abcdef1!"
}
```

**Response:**
```json
{
  "userId": "...",
  "token": "...",
  "role": "subscriber"
}
```

---

### 6.3 GET /api/auth/me

**Header:** `Authorization: Bearer <token>`

**Response includes:** userId, email, role, firstName, lastName, licenceNo, name.

---

### 6.4 GET /api/diary

**Optional query:** `?date=YYYY-MM-DD`. Without date, return all diary entries for the current subscriber.

**Response Shape:**
```json
{
  "meals": [
    {
      "id": 1,
      "date": "2026-04-25",
      "mealType": "BREAKFAST",
      "foodName": "Oatmeal",
      "quantity": "1 bowl",
      "servings": 1,
      "kcal": 150,
      "protein": 5.0,
      "sugar": 1.0
    }
  ]
}
```

Each meal includes id, date, mealType, foodName, quantity, servings, kcal, protein, sugar.

**Note:** Current backend still uses placeholder values for carbs, fat, and time.

---

### 6.5 POST /api/diary and DELETE /api/diary/{id}

**POST Body Example:**
```json
{
  "date": "2026-04-25",
  "mealType": "SNACK",
  "foodName": "Banana",
  "kcal": 105,
  "protein": 1.3,
  "carbs": 27,
  "fat": 0.3,
  "sugar": 14.0
}
```

**POST Response:**
```json
{
  "id": 123
}
```

**DELETE Response:** HTTP 204

---

### 6.6 Exercise APIs

**GET /api/exercise** optionally supports `?date=YYYY-MM-DD`.

**POST Body Example:**
```json
{
  "date": "2026-04-25",
  "activity": "Walking",
  "duration": 30,
  "kcal": 120
}
```

**POST Response:**
```json
{
  "id": 456
}
```

**DELETE /api/exercise/{id}** returns HTTP 204.

---

## 7. Recipes and Recipe Interaction

### 7.1 GET /api/recipes

Returns all recipes for the list page.

Each recipe includes: id, name, emoji, tag, kcal, cost, timeMin, ingredients, steps, averageRating, ratingCount, commentCount.

---

### 7.2 GET /api/recipes/search?q=...

Search by ingredient, name, or tag. `q` can be comma-separated or space-separated.

Blank `q` returns 400.

---

### 7.3 POST /api/recipes

**Request Body Example:**
```json
{
  "name": "Tomato Egg Toast",
  "emoji": "🍅",
  "tag": "Quick",
  "kcal": 320,
  "cost": "2.10",
  "timeMin": 12,
  "ingredients": ["Bread", "Egg", "Tomato"],
  "steps": [
    "Toast bread",
    "Cook egg",
    "Add tomato and serve"
  ]
}
```

**Response:**
```json
{
  "id": 789
}
```

---

### 7.4 Favourites / Ratings / Comments

**Favourites:**
- `GET /api/favourites` returns `[{ recipeId, recipe }]`
- `POST /api/favourites` body: `{"recipeId": 1}`
- `DELETE /api/favourites/{recipeId}` returns 204

**Ratings:**
- `POST /api/ratings` body: `{"recipeId": 1, "score": 5}` (upsert behavior)

**Comments:**
- `GET /api/comments?recipeId=1` returns comment items
- `POST /api/comments` body: `{"recipeId": 1, "text": "Really easy and tasty recipe."}`

Blank comments or HTML tags are rejected.

---

## 8. Professional Module

### 8.1 GET /api/clients

Returns subscribers assigned to the current professional.

Each item includes: userId, name, email, and stats (lastDiaryDate, diaryCount, status).

Subscribers calling this endpoint should receive 403.

---

### 8.2 GET /api/clients/{id}/diary

**Example:** `/api/clients/{clientId}/diary?from=2026-04-01&to=2026-04-30`

**Response:**
```json
{
  "meals": [...],
  "exercise": [...],
  "summary": {...}
}
```

Only the assigned professional can access this endpoint.

---

### 8.3 Messages

**GET /api/messages/{clientId}** returns the conversation between the current user and the target user.

**POST /api/messages** body:
```json
{
  "receiverId": "<userId>",
  "text": "Please reduce sugary drinks this week."
}
```

Only the assigned professional and the corresponding subscriber can access the conversation.

---

### 8.4 Appointments

**GET /api/appointments** returns appointments related to the current user.

**POST /api/appointments** body:
```json
{
  "clientId": "<userId>",
  "date": "2026-04-25",
  "time": "14:30",
  "type": "check-in"
}
```

**PATCH /api/appointments/{id}** body:
```json
{
  "status": "confirmed"
}
```

Allowed statuses: pending, confirmed, cancelled, completed.

---

## 9. Known Limitations

- Diary meal responses still expose placeholder values for carbs, fat, and time.
- There is no delete endpoint yet for comments or ratings.
- Automated tests and CI will be completed by another teammate.

---

## 10. Frontend Integration Checklist

- ✅ Store Bearer token after login and attach it to all protected requests
- ✅ Switch localStorage diary logic to GET / POST / DELETE /api/diary
- ✅ Load recipes from /api/recipes and search with /api/recipes/search?q=...
- ✅ Hook favourite, rating, comment, and exercise actions to their matching APIs
- ✅ Use /api/clients as the professional dashboard entry point
- ✅ Use /api/messages, /api/appointments, and /api/clients/{id}/diary for client detail pages

---

## 11. Suggested Final Demo Flow

1. Login as subscriber (Alice)
2. Show diary entries, nutrition-related pages, and exercise log
3. Open recipes, search by ingredient, favourite a recipe, rate it, and add a comment
4. Switch to professional account (Dr. Rivera)
5. Open clients dashboard and select a client
6. View client diary + exercise summary, send a message, and create an appointment

---

## 12. Quick Troubleshooting

**Problem:** API returns 401 Unauthorized  
**Solution:** Re-login and refresh the Bearer token

**Problem:** API returns 403 Forbidden  
**Solution:** Check if the user role matches the endpoint requirements (subscriber vs professional)

**Problem:** Empty response from /api/diary  
**Solution:** Ensure the user has logged diary entries, or check the date parameter format (YYYY-MM-DD)

**Problem:** Cannot create recipe/comment/rating  
**Solution:** Verify request body format matches the examples above

---

**Document Version:** 1.0  
**Last Updated:** 8 May 2026  
**Backend Team:** Chin Pang Chan, Baiyi He  
**Frontend Integration:** Che Lin