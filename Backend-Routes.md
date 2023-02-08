`HTML`
--
`GET / ` - StaticPagesController#root

`Users`
--
`POST /api/users` - Sign Up User

`GET /api/users/:id` - Get users info

`Products`
--
`GET /api/products/` - Get all shoes

`GET /api/products/brand` - Get all products from that brand

`GET /api/products/:id` - Get shoe with the specific id passed in

`Session`
--
`GET /api/session` - Restore session

`POST /api/session` - Login user

`DELETE /api/session` - Logout user


`Cart`
--
`GET /api/cart` - view shopping cart

`POST /api/cart/:product_id` - add item to cart

`PATCH /api/cart/:product_id` - edit cart item

`DELETE /api/cart/:product_id` - remove cart item

`Favorites`
--
`GET /api/favorite` - view shopping cart

`POST /api/favorite/:product_id` - add item to cart


`DELETE /api/favorite/:product_id` - remove cart item