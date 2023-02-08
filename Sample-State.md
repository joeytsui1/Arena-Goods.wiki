``` javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "coolguy1",
                name: 'Ken Cool'
            },

            2: {
                id: 2,
                username: "sadguy1",
                name: "Jeff Sad"
            },

            3: {
                id: 3,
                username: "madguy1",
                name: "Matt Mad"
            }
        },
        products: {
            1: {
                id: 1,
                productName: "Nike Air Jordan 1 Breds",
                price: 800,
                description: "Very Cool Shoe",
                brand: "Nike",
                imageUrl: "bred.png"
            } ,

            2: {
                id: 2,
                productName: "Nike Dunks Pandas",
                price: 200,
                description: "Very Cool Shoe",
                brand: "Nike",
                imageUrl: "panda.png"
            }, 

            3: {
                id: 3,
                productName: "Nike Off-White Air Max 95s",
                price: 1000,
                description: "Very Cool Shoe",
                brand: "Nike",
                imageUrl: "OW95.png"
            }
        },
        cart: {
            1: {
                id: 1,
                userId: 3,
                productId: 1,
                quantity: 2
            }
        }
    },
     ui: {
        loading: true / false,
         modal: true / false
       },
     errors: {
         login: ["Wrong Username or password"]
     },
     session: {
        currentUserId: 3
    }
}
```