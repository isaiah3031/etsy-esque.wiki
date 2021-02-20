`Sample State`
```
{
  entities: {
    products: {
      123454321: {
        title: 'Shoes',
	tcin: 123454321,
        description: 'Genuine leather',
        price: $20.00
      },
      543214342: {
        title: 'Shoes',
	tcin: 123454321,
        description: 'Genuine leather',
        price: $20.00
      }
    },
    cart: {
      '123454321',
      '543214342',
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reject: ["Must include a comment"],
    story: ["Must include a title, description, and project id"]
  }
}`