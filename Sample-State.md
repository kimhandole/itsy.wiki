```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'john',
        email: 'john@gmail.com'
      },
      2: {
        id: 2,
        username: 'alex',
        email: 'alex@gmail.com'
    },
    products: {
      1: {
        id: 1,
        title: 'gold necklace',
        description: '14k gold necklace',
        price: 278.00,
        sellerId: 1
      },
      2: {
        id: 2,
        title: 'gold bracelet',
        description: '24k gold bracelet',
        price: 880.00,
        sellerId: 2
    },
    reviews: {
      1: {
        id: 1,
        title: 'Love it!'
        body: 'This 14k necklace is one of my fav purchases from this site',
        rating: 5.0,
        authorId: 2,
        productId: 1
      },
      2: {
        id: 2,
        title: 'Little expensive but great overall!'
        body: 'love the color! I wish this was a bit cheaper.',
        rating: 4.5,
        authorId: 1,
        productId: 2
      },
    },
    carts: {
      1: {
        id: 1,
        userId: 2
      },
      2: {
        id: 2,
        userId: 1
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body and/or rating cannot be blank"],
    productForm: ["Please fill out all product details"]
  },
  session: { currentUserId: 1 }
}

