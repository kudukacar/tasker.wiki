### Users
* id: integer, not null, primary key
* first_name: string, not null
* last_name: string, not null
* email: string, not null, indexed, unique
* zipcode: integer, not null
* password_digest: string, not null
* session_token: string, not null, indexed, unique
* skills_description: string, not null
* tasker: boolean, not null
* created_at: date time, not null
* updated_at: date time, not null

### Tasks
* id: integer, not null, primary key
* task_category_id: integer, not null, foreign key
* detail: string, not null
* tasker_id: integer, not null, foreign key
* user_id: integer, not null, foreign key
* status: string, not null
* date: date, not null
* size: string, not null
* start address: string, not null
* end address: string
* created_at: date time, not null
* updated_at: date time, not null

### Task_categories
* id: integer, not null, primary key
* title: string, not null
* created_at: date time, not null
* updated_at: date time, not null

### Tasker_task_categories
* id: integer, not null, primary key
* task_type_id: integer, not null, foreign key
* tasker_id: integer, not null, foreign key
* hourly_rate: integer, not null
* created_at: date time, not null
* updated_at: date time, not null
