Home
Introduction
Brief overview of the project.
Goals and objectives of the e-commerce backend.
Getting Started
Prerequisites
Software requirements (e.g., JDK, Maven, etc.).
Installation
Step-by-step instructions to set up the project locally.
Running the Application
How to run the application on a local development environment.
Architecture
System Architecture
High-level overview of the system.
Diagram of the architecture.
Key Components
Description of the main components and their responsibilities.
Database Schema
ER diagram and explanation of the database schema.
API Documentation
Overview
General information on how to use the API.
Cart Management
PUT /api/cart/add: Add an item to the cart.
GET /api/cart/: Retrieve the user’s cart.
Admin Product Controller
PUT /api/admin/products/{productId}/update: Update product details.
POST /api/admin/products/{productId}/delete: Delete a product.
POST /api/admin/products/creates: Create a new product.
POST /api/admin/products/: Additional endpoint for product creation.
GET /api/admin/products/all: Retrieve all products.
Admin Order Controller
PUT /api/admin/orders/{orderId}/ship: Mark an order as shipped.
PUT /api/admin/orders/{orderId}/deliver: Mark an order as delivered.
PUT /api/admin/orders/{orderId}/confirmed: Confirm an order.
PUT /api/admin/orders/{orderId}/cancel: Cancel an order.
GET /api/admin/orders/: Retrieve all orders.
DELETE /api/admin/orders/{orderId}/delete: Delete an order.
Auth Controller
POST /auth/signup: User signup.
POST /auth/signin: User signin.
Review Controller
Endpoints for creating and retrieving reviews.
Rating Controller
Endpoints for creating and retrieving ratings.
Order Controller
Endpoints for creating and retrieving orders.
User Controller
Endpoint for retrieving user profiles.
Product Controller
Endpoints for retrieving product details.
Contributing
Guidelines
Code of conduct.
Contribution guidelines (how to submit issues and pull requests).
Development Workflow
Branching strategy.
Code review process.
Roadmap
Planned Features
List of upcoming features and improvements.
Milestones
Key milestones and release plan.
FAQ
Common Questions
Frequently asked questions and answers.
Troubleshooting
Common issues and their solutions.
License
License Information
Detailed license information for the project.