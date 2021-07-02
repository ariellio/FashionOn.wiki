
``````
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Ariel",
        email: "arlo@gmail.com"
      },
      2: {
        id: 2,
        name: "Jess",
        email: "jlow@gmail.com"
      },
      3: {
        id: 3,
        name: "Jake",
        email: "cj@gmail.com"
      }
    },
    items: {
      11: {
        id: 11,
        Title: "Yeezy 350",  
        description: 'Like always Yeezy got that fresh fit for yall',
        price: "$850"
        seller_id: 303,
        category_id: 4
      },
      25: {
        id: 25,
        Title: "Raf Simmons Jeans",  
        description: "Raf with the jeans that'll set you apart",
        price: "$1150"
        seller_id: 55,
        category_id: 6
      },
     44: {
        id: 44,
        Title: 'Supreme Tee',  
        description: 'The freshest of fits',
        price: "$1247"
        seller_id: 474,
        category_id: 2
      }
    },
 cartItems: {
       71: {
          id: 74,
          user_id: 41,
          item_id: 4
       },
       56: {
          id: 44,
          user_id: 21,
          item_id: 8
       },
       36: {
          id: 24,
          user_id: 41,
          item_id: 5
       }
     },
favorites: {
       71: {
          id: 34,
          user_id: 11,
          item_id: 3
       },
       33: {
          id: 14,
          user_id: 91,
          item_id: 6
       },
       23: {
          id: 24,
          user_id: 68,
          item_id: 86
       },
  reviews: {
       7: {
          id: 7,
          rating: 4,
          Title: "Love This hoodie",
          body: "Super comfy and warm. I even wear it when its 100 degrees"
          user_id: 3,
          item_id: 4,
          created_at: "09/04/2021"
       }
      73: {
          id: 73,
          rating: 3,
          Title: "I've had better",
          body: "This is okayyyy. Could be better. Could be worse. Its....okay"
          user_id: 8,
          item_id: 5,
          created_at: "01/04/2018"
       }
      38: {
          id: 38,
          rating: 5, 
          Title: "I'm content",
          body: "I made a great purchase. Nothing left to say"
          user_id: 8,
          item_id: 43,
          created_at: "09/08/2017"
       }
    },
  shopping_cart: {
      32: {
          id: 32,
          quantity: 5,
          item_id: 7,
          user_id: 98
        },
      65: {
          id: 65,
          quantity: 53,
          item_id: 34,
          user_id: 7
        },
      31: {
          id: 31,
          quantity: 6,
          item_id: 3,
          user_id: 78        
        }
     },
 reviews: 
  ui: {
    loading: true/false,
    modal: open/close
  },
  errors: {
    login: ["Incorrect username/password combination"],
    rating: ["Reviews need a rating"],
    checkout: ["Cart needs at least one item to checkout"],
    item: ["Item is out of stock!"]
  },
  session: { currentUserId: 12 }
}
`