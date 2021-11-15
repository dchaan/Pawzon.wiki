```js
{
    entities: {
        users: {
            1: {
              id: 1,
              email: 'dchaan1@gmail.com',
              fullName: 'David Chan'
              }
            2: {
                id: 2,
                email: 'jolene.domingo@gmail.com',
                fullName: 'Jolene Domingo'
            },
            3: {
                id: 3,
                email: 'thomasqphung415@gmail.com',
                fullName: 'Thomas Phung'
                }
        },
        products: {
            1: {
                id: 1,
                title: 'Laptop Stand',
                description: 'Aluminum laptop computer stand'
                price: 26.99,
                inventory: 100
            }
            2: {
                id: 2,
                title: 'Men's Multivitamin',
                description: 'Men''s daily multivitamin'
                price: 14.99,
                inventory: 100
            }
            3: {
                id: 3,
                title: 'Toothpaste',
                description: 'Whitening toothpaste'
                price: 10.78,
                inventory: 100
            }
            4. {
                id: 4,
                title: 'Gatorade',
                description: 'Lemon-Lime flavor - Pack of 12'
                price: 12.00,
                inventory: 100: 
            }
        },
        categories: {
            1: {
                id: 1,
                name: 'Electronics',
            },
            2: {
                id: 2,
                name: 'Health',
            },
            3: {
                id: 3,
                name: 'Personal Care',
            },
            4: {
                id: 4,
                name: 'Food',
            }
        },
        reviews: {
            1: {
                id: 1,
                title: '9/10 solid product',
                body: 'Great laptop stand. Works well and helps keep my back straight while working.',
                rating: 4,
                reviewerId: 1,
                productId: 1,
                dateCreated: 'Nov 14, 2021'
            },
            2: {
                id: 2,
                title: 'terrible, never buying again',
                body: 'The toothpaste tasted gross and left my mouth dry.',
                rating: 1,
                reviewerId: 1,
                productId: 3,
                dateCreated: 'Nov 13, 2021'
            }
        },
        cartItems: { 
           1: { 
               id: 1,
               productQuantity: 1,
               productId: 1,
               shopperId: 1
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