Cart Management
Add item to cart: PUT /api/cart/add
Get user cart: GET /api/cart/
Admin Product Controller
Update product: PUT /api/admin/products/{productId}/update
Delete product: POST /api/admin/products/{productId}/delete
Create product: POST /api/admin/products/creates
Additional create product endpoint: POST /api/admin/products/
Get all products: GET /api/admin/products/all
Admin Order Controller
(Endpoints for handling orders such as shipping, delivery, confirmation, cancellation, and deletion are implied but not shown in the screenshot)
Other Controllers (Implied)
Auth Controller: Handles user signup and signin
Review Controller: Manages creation and retrieval of reviews
Rating Controller: Manages creation and retrieval of ratings
Order Controller: Handles order creation and retrieval
User Controller: Manages user profiles
Product Controller: Manages retrieval of product information
Schemas
A list of data structures such as AddItemRequest, ApiResponse, Address, Category, PaymentInformation, Product, Rating, Review, Size, User, Order, OrderItem, PaymentDetails, AuthResponse, LoginRequest, ReviewRequest, RatingRequest, CreateProductRequest, PageProduct, PageableObject, SortObject, Cart, CartItem

Cart Management
Add item to cart: PUT /api/cart/add
Get user cart: GET /api/cart/
Admin Product Controller
Update product: PUT /api/admin/products/{productId}/update
Delete product: POST /api/admin/products/{productId}/delete
Create product: POST /api/admin/products/creates
Additional create product endpoint: POST /api/admin/products/
Get all products: GET /api/admin/products/all
Admin Order Controller
Ship order: PUT /api/admin/orders/{orderId}/ship
Deliver order: PUT /api/admin/orders/{orderId}/deliver
Confirm order: PUT /api/admin/orders/{orderId}/confirmed
Cancel order: PUT /api/admin/orders/{orderId}/cancel
Get all orders: GET /api/admin/orders/
Delete order: DELETE /api/admin/orders/{orderId}/delete

