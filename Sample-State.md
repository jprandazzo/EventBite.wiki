```javascript
{ 
  users: {
      1: {
          id: 1,
          firstName: "Edward",
          lastName: "Cullen",
          email: ilovebella@forks.wa,
          likedEvents: [3,4,12,15,32]
          organizedEvents: [1,2],
          attendingEvents: [3,4,5,12,9,15],
          orders: [22,20,16,8,7]
      },
      2: {
          id: 2,
          first_name: "Michael",
          last_name: "Morbius",
          email: ppsucks@empire.edu,
          likedEvents: [1,5,31]
          organizedEvents: [3,2,26,8,14,7],
          attendingEvents: [1,4,5,6],
          orders: [19,31,22,14]
      },
  },
  events: {
      1: {
          address: '1000 5th Ave, New York, NY 10028',
          capacity: 200,
          description: 'Embrace the enigmatic allure of the night at 
            the Met, a mesmerizing event tailored for the connoisseurs of 
            art and culture (and those who enjoy it). Wander through the 
            hallowed halls of the museum as darkness descends, surrounded 
            by breathtaking exhibits that echo tales of immortal mysteries. 
            Lurk in shadowy corridors and indulge in the haunting melodies 
            of live music as you dine on the unsuspecting wanderer. Meet 
            fellow nocturnal enthusiasts, revel in forbidden arts, and 
            let the ambiance transport you to a night of timeless 
            elegance and eternal intrigue.',
          eventCategory: 'community_culture',
          eventType: 'attraction',
          id: 1,
          imgUrl: "https://eventbite-dev.s3.amazonaws.com/img1.jpg"
          organizerName: "Count Orlok Foundation",
          price: 60,
          ticketsSold: 11
          timestampEnd: "2023-10-10T22:00:00.000Z",
          timestampStart: "2023-10-10T19:00:00.000Z",
          title: 'Nocturnal Museum Soiree, Taste the Elite',
          venueName: 'Metropolitan Museum of Art'
      },
      2: {
          address: '4 Pennsylvania Plaza, New York, NY 10001',
          capacity: 3000,
          description: "Embrace the ethereal enchantment of Twilight 
            Serenade, a mesmerizing concert experience tailor-made for 
            the nocturnal souls of the undead. Join us as the bewitching 
            voice of Florence Welch and the haunting melodies of the 
            Machine weave a tapestry of darkly poetic ballads and
            powerful anthems. Feel something, while you taste something. 
            Immerse yourself in the spellbinding atmosphere of the night, 
            where the music ignites the immortal spirit within. 
            Dance with fellow vampires and let the music carry you 
            on a journey through the mystical realms of your immortal 
            heart as dine on someone else's.",
          eventCategory: 'music',
          eventType: 'concert_performance',
          id: 2,
          imageUrl: "https://eventbite-dev.s3.amazonaws.com/img2.jpg"
          organizerName: 'Florence and the Machine',
          price: 125,
          timestampStart: "2024-04-15T20:00:00.000Z",
          timestampEnd: "2024-04-15T23:00:00.000Z",
          title: 'Florence and the Machine - Dance Frenzy',
          venueName: 'Madison Square Garden',
      },
  session: {
      user: {
          id: 1,
          firstName: "Edward",
          lastName: "Cullen",
          email: ilovebella@forks.wa,
          likedEvents: [3,4,12,15,32]
          organizedEvents: [1,2],
          attendingEvents: [3,4,5,12,9,15],
          orders: [22,20,16,8,7]
      },
  },
  search: {
      3: {
          id: 2=3,
          address: "Avant Gardner, Brooklyn",
          capacity: 67,
          description: "Unleash your immortal dance moves and embrace 
            the night at Eternal Disco, the disco rave that beckons 
            creatures of the darkness. Lose yourself (and find many a 
            willing victim) in the hypnotic beats of pulsating 
            disco classics and modern remixes that transcend time. Dance
            and feast beneath a mesmerizing spectacle of strobe lights, 
            transforming the venue into a neon-lit 
            nocturnal hellscape. Wreak havoc as everyone is distracted;
            the lambs have come willingly to this slaughter. Come, let 
            your fangs down, and groove into the dawn of eternity!",
          eventCategory: "music",
          eventType: "party_social_gathering",
          "https://eventbite-dev.s3.amazonaws.com/img3.jpg"
      },
  },
  orders: {
      1: {
          createdAt: "2023-08-04T11:40:19.271Z",
          eventId: 3,
          id: 1,
          numTickets: 4,
          ticketholderId: 1
      },
      3: {
          createdAt: "2023-08-04T11:40:19.302Z",
          eventId: 3,
          id: 3,
          numTickets: 16,
          ticketholderId: 1
      } 
  }
}        
```