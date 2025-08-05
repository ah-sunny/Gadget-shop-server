# Gadget Shop Server

**Live Demo:** [https://gadget-shop-4242.web.app/](https://gadget-shop-4242.web.app/)

**Client-Side Code:** [https://github.com/ah-sunny/Gadget-shop-clint](https://github.com/ah-sunny/Gadget-shop-clint)

This is the server for the Gadget Shop e-commerce application. It is a Node.js application built with Express, and it uses MongoDB for data storage. The server provides a RESTful API for managing products, users, and authentication.

## Features

- **RESTful API:** A complete RESTful API for managing products, users, and authentication.
- **Authentication:** Secure user authentication using JSON Web Tokens (JWT).
- **Role-Based Access Control:** Middleware to restrict access to certain routes based on user roles (e.g., seller).
- **Product Management:** Operations for creating, reading, updating, and deleting products.
- **Advanced Filtering and Sorting:** Filter and sort products by various attributes, such as title, category, brand, and price.
- **Pagination:** Paginate product lists to improve performance and user experience.

## Technologies Used

- **Node.js:** A JavaScript runtime for building server-side applications.
- **Express:** A fast, unopinionated, minimalist web framework for Node.js.
- **MongoDB:** A NoSQL database for storing product and user data.
- **JSON Web Token (JWT):** A compact, URL-safe means of representing claims to be transferred between two parties.
- **CORS:** A package for providing a Connect/Express middleware that can be used to enable CORS with various options.
- **dotenv:** A zero-dependency module that loads environment variables from a `.env` file into `process.env`.

## API Endpoints

| Method | Endpoint         | Description                                                                                              |
| ------ | ---------------- | -------------------------------------------------------------------------------------------------------- |
| `POST` | `/jwt`           | Generates a JWT for a user.                                                                              |
| `POST` | `/users`         | Creates a new user.                                                                                      |
| `GET`  | `/users/:email`  | Retrieves a user by email.                                                                               |
| `POST` | `/products`      | Creates a new product (requires seller authentication).                                                  |
| `GET`  | `/all-product`   | Retrieves a list of all products with support for filtering, sorting, and pagination.                    |

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Node.js (v14 or later)
- npm (v6 or later)
- MongoDB

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/ah-sunny/Gadget-shop-server.git
   ```
2. Install NPM packages
   ```sh
   npm install
   ```
3. Create a `.env` file in the root directory and add the following environment variables:
   ```
   DB_USER=<your-mongodb-username>
   DB_PASS=<your-mongodb-password>
   ACCESS_TOKEN=<your-jwt-secret>
   ```

### Usage

To start the development server, run the following command:

```sh
npm start
```

This will start the server at `http://localhost:4000`.

## 👤 Author

**Arafat Sunny**  
B.Sc in CSE, National Institute of Textile Engineering and Research (NITER)  
MERN Stack Developer <br/>
| [LinkedIn](https://linkedin.com/in/-sunny) | [GitHub](https://github.com/ah-sunny) |