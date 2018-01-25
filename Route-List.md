Here are the defined routes and what they do.

| Route                     | Notes                                        |
| ------------------------- |:-------------------------------------------- |
| GET /                     | Displays home of app for authenticated shops |
| GET /login                | Displays login/install page                  |
| POST/GET /authenticate    | Authenticates the shop/installs the shop     |
| GET /billing              | Sends user to billable screen (if enabled)   |
| GET /billing/process      | Processes the customer's billing response    |
