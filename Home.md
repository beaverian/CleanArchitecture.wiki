# Clean Architecture E-Commerce Application

Welcome to the documentation for the Clean Architecture E-Commerce Application. This document aims to provide an overview of the application's architecture, including its design principles, structure, and how different components interact within the Clean Architecture framework.

## Table of Contents

- [Introduction](#introduction)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Core Domain](#core-domain)
- [Application Layer](#application-layer)
- [Infrastructure Layer](#infrastructure-layer)
- [Presentation Layer](#presentation-layer)
- [Getting Started](#getting-started)
- [Contributing](#contributing)

## Introduction

This project is an e-commerce platform designed following the principles of Clean Architecture. The main goal is to create a system that is easy to maintain, test, extend, and deploy, with a strong separation of concerns and dependencies.

## Architecture Overview

Clean Architecture involves organizing the project into layers with strict boundaries. The main layers include:

- **Core Domain**: Contains the business logic and entities.
- **Application Layer**: Houses use cases and orchestrates the flow of data to and from the domain entities.
- **Infrastructure Layer**: Implements external concerns such as database access, file storage, and external services.
- **Presentation Layer**: Interfaces with the application users, presenting data and capturing user input.

## Project Structure

/CleanArchitectureECommerce
/src
/Core
/Application
/Infrastructure
/WebApi
/tests
/Core.UnitTests
/Application.UnitTests
/Infrastructure.IntegrationTests
/WebApi.IntegrationTests


## Core Domain

The Core Domain is at the heart of our application. It contains all business logic and entities. For example:

- **Entities**: Product, Customer, Order
- **Interfaces**: Repositories and services definitions

## Application Layer

The Application Layer contains application logic and is responsible for orchestrating the flow of data between the user interface and the domain. It implements CQRS patterns through MediatR for commands and queries.

- **Commands**: AddProduct, UpdateProduct
- **Queries**: GetProductById, GetAllProducts
- **DTOs**: ProductDto, OrderDto

## Infrastructure Layer

This layer implements interfaces defined in the Core, providing concrete implementations for data access, file storage, and external services:

- **Repositories**: ProductRepository, CustomerRepository
- **Services**: EmailService, PaymentGateway

## Presentation Layer

The Presentation Layer is implemented as a WebAPI project, exposing RESTful endpoints to the client applications:

- **Controllers**: ProductsController, OrdersController

## Getting Started

To get started with development:

1. Clone the repository: `git clone https://...`
2. Navigate to the `WebApi` project and run `dotnet run`.
3. Access the API through `http://localhost:5000`.

## Contributing

We welcome contributions! Please read our [Contributing Guidelines](CONTRIBUTING.md) for more information on how to get started.

---

For detailed API documentation, visit [Swagger UI](http://localhost:5000/swagger) after starting the application.

