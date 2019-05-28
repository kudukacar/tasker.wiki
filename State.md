```
{
  **entities**: {
    **Task_categories**: {
      1: {
        id: 1,
        title: "home improvement",
      },
    },
    **users**: {
      1: {
        id: 1,
        first_name: user,
        last_name: username,
        email: "user@gmail.com",
        task_ids: [1, 3],        
      },
    },
    **tasker**: {
      1: {
        id: 1,
        first_name: "Task",
        last_name_initial: "T",
        skills_description: "Home improvement expert for over 20 years",
        image_url:"www.photo.com" (from AWS)
        task_category_ids_hourly_rates: [{1:40}, {3:60}],        
      },
    },
    **tasks**: {
      1: {
        id: 1,
        user_id: 1,
        tasker_id: 1,
        detail: "fix a leaky faucet",
        start_address:"22 West 38th Street, NY NY",
        end_address:,
        size:"small",
        status: "booked",
        date: 06/06/2019
      },
    }
  },
  **ui**: {
    loading: true/false
  },
  **errors**: {
    login: ["Incorrect username/password combination"],
    TaskForm: ["detail cannot be blank"],
  },
  **session**: { currentUserId: 1 }
}
```
