```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "casey.morning@gmail.com"
            },
            5: {
                id: 5,
                email: "abeaz8031@gmail.com"
            },
            12: {
                id: 12,
                email: "john_walter_cena@yahoo.com"
            }
        },
        items: {
            42: {
                id: 42,
                name: "Mountain Lion",
                price: 895.99,
                description: "Mountain Lions are dangerous creatures who spend most of their time stalking their prey in the mountains."
            },
            152: {
                id: 152,
                name: "Pelican",
                price: 4.69,
                description: "Pelicans are flying creatures that often are seen flying in beaches. Make sure you pay attention to their beaks!"
            },
            189: {
                id: 189,
                name: "Blue Whale",
                price: 19599.99,
                description: "Blue whales are the largest mammal on earth. Despite their size, they are peaceful creatures who are not apex predators."
            }
        },
        cartItems: {
            4: {
                id: 4,
                quantity: 3,
                user_id: 5,
                item_id: 42
            },
            12: {
                id: 12,
                quantity: 1,
                user_id: 12,
                item_id: 42,
            },
            19: {
                id: 19,
                quantity: 16,
                user_id: 1,
                item_id: 189
            }
        },
        reviews: {
            54: {
                id: 54,
                rating: 4,
                body: "Loving my purchase, but unfortunately I can't fit them all in my house's fishtank! I left one in the pool in the park.",
                commenter_id: 5,
                item_id: 189

            },
            66: {
                id: 66,
                rating: 2,
                body: "Make sure you don't leave your mountain lion alone with your pets. I miss you, Rex.",
                commenter_id: 12,
                item_id: 42
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: { currentUserId: 5 }
}
```