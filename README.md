# Go Simple CRUD

A clean **Go (`net/http`)** MVC web application implementing Create, Read, Update, and Delete (CRUD) operations for **Categories** and **Products** backed by **MySQL**.

![Go](https://img.shields.io/badge/Go-1.25-00ADD8?style=flat-square&logo=go&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## Project Structure

```text
golang-simple-crud/
├── config/         # MySQL database connection
├── controllers/    # HTTP handlers (Home, Category, Product)
├── entities/       # Domain structs (Category, Product)
├── models/         # Database queries
├── views/          # HTML templates
└── main.go         # Server & route registration (:8080)
```

## Routes

- `GET /` — Home page
- `/categories`, `/categories/add`, `/categories/edit`, `/categories/delete`
- `/products`, `/products/add`, `/products/detail`, `/products/edit`, `/products/delete`

## Getting Started

```bash
git clone https://github.com/FerryCalvin/golang-simple-crud.git
cd golang-simple-crud
go mod tidy
go run main.go
```

The server starts on `http://localhost:8080`. Ensure your MySQL instance is running and configured in `config/database.go`.

## License

This project is licensed under the [MIT License](LICENSE).
