```javascript
{
  users: {
      1: {
        id: 1,
        first_name: "Edward"
        last_name: "Cullen"
        email: ilovebella@forks.wa
        produced_events: [1, 2]
        registered_events: [3, 4, 5]
      },
      2: {
        id: 2,
        first_name: "Michael"
        last_name: "Morbius"
        email: ppsucks@empire.edu
        produced_events: [3]
        registered_events: [1, 4, 5, 6]
      },
      3: {
        id: 3,
        first_name: "Buffy"
        last_name: "Summers"
        email: vslayer.msn.com
        produced_events: [3]
        registered_events: [1, 4, 5, 6]
      },
  },
  events: {
      1: {
        id: 1,
        date: 2023-08-01 18:00:00
        location: "Little Italy, New York, NY"
        num_tickets: 2000
        name: "Little Italy Food Festival",
        category: "Food & Drink"
        description: "Come enjoy some Italian food!"
        price: 10,
        producer_id: 1
        ticketholders: [2, 3, 4]
      },
      2: {
        id: 2,
        date: 2023-08-02 21:00:00
        location: "Madison Square Garden, New York, NY"
        num_tickets: 1000
        name: "Florence Dance Fever Tour"
        category: "Music"
        description: "Great music, also there are many people dressed like vampires so you'll blend right in"
        price: 100
        producer_id: 5
        ticketholders: [6, 7, 8]
      },
   },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Description cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```