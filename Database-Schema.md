
## Users
| **field name**    | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | primary key, indexed, not null |
| `first_name`      | string        | not null                       |
| `last_name`       | string        | not null                       |
| `email`           | string        | not null, indexed, unique      |
| `password_digest` | string        | not null                       |
| `session_token`   | string        | not null, indexed, unique      |

`has_many attending_events (through tickets, source: event)`
<br>
`has_many organied_events (through tickets, source: event)`
<br>
<br>
## Events


` belongs_to organizer, class_name: User `<br>
` has_many attendees, class_name: User `
<br><br>
## Tickets (joins users and events)
* id
* belongs_to user
* belongs_to ticket
* belongs_to organizer


**BONUS **
## Follows

## Likes

