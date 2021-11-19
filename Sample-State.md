```js
{
    entities: {
        users: {
            1: {
              id: 1,
              email: 'dchaan1@gmail.com',
              name: 'David Chan',
              cart_id: 1,
              review_id: [1]
              }
        },
        products: {
            1: {
                id: 1,
                product_name: 'Dog Bed',
                description: 'Round fluffy dog bed',
                price: 49.99,
                category_id: [1,3],
                cart_id: [1],
                review_id: []
            }
            2: {
                id: 2,
                title: 'Cat bed',
                description: 'Furry cat bed',
                price: 39.99,
                category_id: [2,3],
                cart_id: [2],
                review_id: [1]
            }
        },
        categories: {
            1: {
                id: 1,
                category_name: 'Dogs',
            },
            2: {
                id: 2,
                category_name: 'Cats',
            },
            3: {
                id: 3,
                category_name: 'Beds',
            }
        },
        reviews: {
            1: {
                id: 1,
                rating: 4,
                comment: 'Amazing bed. Scooby loves it!',
                user_id: 1,
                product_id: 1,
                dateCreated: 'Nov 14, 2021'
            },
        },
        cart: {
           1: { 
               id: 1,
               total: 49.99,
               user_id: 1,
               product_id: [1]
            }
        },
        orders: {
              1: {
                 id: 1,
                 user_id: 1
              }
        }
    }
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect credentials. Please try again."],
      signup: ["Invalid username or password."]
    },
    session: { 
      currentUser: 1
    }
  }