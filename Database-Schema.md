## Users
<br>
```javascript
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
```
`has_many :organized_events, class_name: :Event, foreign_key: :organizer_id, inverse_of: :organizer, <br>
      dependent: :destroy`
<br>
`has_many :likes, class_name: :Like, foreign_key: :liker_id, dependent: :destroy`
<br>
`has_many :liked_events, through: :likes, source: :event`
<br><br><br>
## Events
<br>
```javascript
| **field name**    | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | :bigint       | primary key, not null          |
| `address`         | :string       | not null                       |
| `capacity`        | :integer      | not null                       |
| `description`     | :text         | not null                       |
| `event_category`  | :string       |                                |
| `event_type`      | :string       |                                |
| `organizer_name`  | :string       | not null                       |
| `price`           | :decimal(, )  | not null                       |
| `tickets_sold`    | :integer      | default(0), not null           |
| `timestamp_end`   | :datetime     | not null                       |
| `timestamp_start` | :datetime     | not null                       |
| `title`           | :string       | not null                       |
| `venue_name`      | :string       | not null                       |
| `created_at`      | :datetime     | not null, indexed, unique      |
| `updated_at`      | :datetime     | not null                       |
| `organizer_id`    | :bigint       | not null, foreign key          |
```
<br><br>

` belongs_to organizer, class_name: User `<br>
` has_many attendees, class_name: User `
<br><br><br>

## Orders
<br>
```javascript
| **field name**    | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | :integer      | primary key, not null |
| `num_tickets`     | :integer      | not null              |
| `created_at`      | :datetime     | not null              |
| `updated_at`      | :datetime     | not null              |
| `event_id`        | :bigint       | foreign key           |
| `ticketholder_id` | :string       | foreign key           |
```
<br><br>
`belongs_to :ticketholder`
`belongs_to :event`
<br><br><br>

##Likes
<br>
```javascript
| **field name**    | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | :bigint       | primary key, not null |
| `created_at`      | :datetime     | not null              |
| `updated_at`      | :datetime     | not null              |
| `liker_id`        | :bigint       | foreign key           |
| `event_id`        | :bigint       | foreign key           |
```
<br><br><br>

**BONUS **
## Follows

