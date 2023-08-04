
## Users
| **field name**    | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | :bigint       | primary key, not null          |
| `first_name`      | :string       | not null                       |
| `last_name`       | :string       | not null                       |
| `email`           | :string       | not null, indexed, unique      |
| `password_digest` | :string       | not null                       |
| `session_token`   | :string       | not null, indexed, unique      |
| `created_at`      | :datetime     | not null                       |
| `updated_at`      | :datetime     | not null                       |

`has_many :organized_events, class_name: :Event, foreign_key: :organizer_id, inverse_of: :organizer, dependent: :destroy`
<br>
`has_many :likes, class_name: :Like, foreign_key: :liker_id, dependent: :destroy`
<br>
`has_many :liked_events, through: :likes, source: :event`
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

