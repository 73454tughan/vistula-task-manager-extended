# Vistula Task Manager Extended

**Student ID:** 73454 (Tughan Bulut Kurtulus)
**Deployed Application:** https://73454tughan.github.io/vistula-task-manager-extended/

---

## Database Structure

The application uses a PostgreSQL database hosted on Supabase with two tables:

### categories
| Column | Type | Requirements |
|--------|------|-------------|
| id | BIGINT | Primary key, auto-generated |
| name | TEXT | Required |

### 	asks
| Column | Type | Requirements |
|--------|------|-------------|
| id | BIGINT | Primary key, auto-generated |
| title | TEXT | Required |
| description | TEXT | Optional |
| completed | BOOLEAN | Default false |
| category_id | BIGINT | Foreign key → categories.id |

### Relationship Between tasks and categories
categories and tasks have a **one-to-many (1:N)** relationship. Each category can contain multiple tasks. Each task belongs to exactly one category via the category_id foreign key.

---

## Example REST API Requests

- **Get all categories:** `GET /rest/v1/categories?select=*`
- **Create a category:** `POST /rest/v1/categories` body: `{"name":"University"}`
- **Get tasks with category names:** `GET /rest/v1/tasks?select=*,categories(name)`
- **Filter by category:** `GET /rest/v1/tasks?category_id=eq.1`
- **Filter incomplete tasks:** `GET /rest/v1/tasks?completed=eq.false`
- **Update a task:** `PATCH /rest/v1/tasks?id=eq.1` body: `{"title":"Updated","category_id":2}`

---

## Team Collaboration – Pull Requests

- **Partner PR (Cihan 70407 added statistics.html to this repo):** https://github.com/73454tughan/vistula-task-manager-extended/pull/1
- **My PR (Tughan 73454 added statistics.html to Cihan's repo):** https://github.com/0CEK9/vistula-task-manager-extended/pull/1