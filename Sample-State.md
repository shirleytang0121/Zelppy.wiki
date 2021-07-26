```javascript
{
    entities: {
		users: {
            1: {
                id: 1,
                email: 'abc@aa.io',
                lastname: 'White',
                firstname: 'Mary',
                birthday: '1977-2-1'
            },
            2: {
                    id: 2,
                    email: 'abcde@aa.io',
                    lastname: 'Black',
                    firstname: 'Mary',
                    birthday: '1977-3-1'
                }
        },
		businesses: {
            1: {
                id: 1,
                name: 'Shakeshacks',
                address: '1450 South Dixie Highway (US1)',
                city: 'Coral Gables',
                state: 'FL' 
                zipcode: 33146
            },
            2: {
                id: 2,
                name: 'Eataly NYC Flatiron',
                address: '200 5th Ave',
                city: 'New York',
                state: 'NY' 
                zipcode: 10010
            }
        },
        reviews: {
            1: {
            id: 1,
            body: "Good",
            rating: 5,
            price_range: "$$",
            user_id: 1,
            business_id: 2
      },
            2: {
                id: 2,
                body: "Not too bad",
                rating: 4,
                price_range: "$",
                user_id: 2,
                business_id: 1
            }
        },
        categories: {
            1: {
                id: 1,
                category_name: "Burger"
            },
            2: {
                id: 2,
                category_name: "Italian Food"
            }
        },
        likes:{
            1:{
                id: 1,
                user_id:1,
                review_id: 1
            },
            2: {
                id: 2,
                user_id:1,
                review_id: 2
            }
        },
        business_categories: {
             1:{
                id: 1,
                category_id:1,
                business_id: 1
            },
            2: {
               id: 2,
               category_id:2,
               business_id: 2 
            }
        }

	},
	session: {
		currentUser: 1
	},
	ui: {
		 loading: true/false
	},
	errors: {
		userErrors: ["Incorrect username/password combination"],
		businessErrors: ["business name can't be empty"],
                reviewErrors: ["rating can't be empty"]
	}
}

