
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
  reviews: {
       7: {
          id: 7,
          rating: 4,
          body: "This is awesomely awesome"
          user_id: 3,
          item_id: 4,
          created_at: "09/04/2021"
       }
      73: {
          id: 73,
          rating: 3,
          body: "This is okayly awesome"
          user_id: 8,
          item_id: 5,
          created_at: "01/04/2018"
       }
      38: {
          id: 38,
          rating: 5,
          body: "This is too good"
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