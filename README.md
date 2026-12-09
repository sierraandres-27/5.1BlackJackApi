# Basic Implementation of a Reactive Application with Spring WebFlux

## Description

The goal of this project is to develop a reactive application using **Spring WebFlux** and **MongoDB**. The application provides functionality for a **Blackjack** game, including creating games, playing rounds, and managing player rankings.

## Main Features

### Basic Implementation

- **Development of a reactive application** using Spring WebFlux, including reactive MongoDB configuration.
- **Global exception handling** through the implementation of a `GlobalExceptionHandler`.
- **Database configuration** to work with two database systems: MySQL and MongoDB.
- **Unit testing** of at least one controller and one service using **JUnit** and **Mockito**.
- **Automatic API documentation** using **Swagger**.

## Blackjack Game Endpoints

### Create a Game

- **Method**: `POST`
- **Description**: Creates a new Blackjack game.
- **Endpoint**: `/game/new`
- **Request Body**:
  - `nombre`: Player's name.
- **Successful Response**:
  - Status code `201 Created` with information about the newly created game.

### Get Game Details

- **Method**: `GET`
- **Description**: Retrieves the details of a specific Blackjack game.
- **Endpoint**: `/game/{id}`
- **Input Parameters**: Unique game identifier (`id`).
- **Successful Response**:
  - Status code `200 OK` with detailed information about the game.

### Play a Game

- **Method**: `POST`
- **Description**: Makes a move in an existing Blackjack game.
- **Endpoint**: `/game/{id}/play`
- **Input Parameters**:
  - `id`: Unique game identifier.
  - `jugada`: Move details (e.g., move type and bet amount).
- **Successful Response**:
  - Status code `200 OK` with the result of the move and the current game state.

### Delete a Game

- **Method**: `DELETE`
- **Description**: Deletes an existing Blackjack game.
- **Endpoint**: `/game/{id}/delete`
- **Input Parameters**: Unique game identifier (`id`).
- **Successful Response**:
  - Status code `204 No Content` if the game is successfully deleted.

### Get Player Rankings

- **Method**: `GET`
- **Description**: Retrieves player rankings based on their performance in Blackjack games.
- **Endpoint**: `/ranking`
- **Input Parameters**: None.
- **Successful Response**:
  - Status code `200 OK` with a list of players sorted by ranking position and score.

### Update Player Name

- **Method**: `PUT`
- **Description**: Updates a player's name in an existing Blackjack game.
- **Endpoint**: `/player/{playerId}`
- **Request Body**:
  - `nombre`: New player name.
- **Input Parameters**: `playerId`: Unique player identifier.
- **Successful Response**:
  - Status code `200 OK` with the updated player information.

---

## Level 2: Dockerizing the Application

Follow these steps to dockerize the application:

### Step 1: Create the Dockerfile

Create a file named `Dockerfile` in the root directory of the project with the following content:

```dockerfile
# Use an official OpenJDK base image
FROM openjdk:17-jdk-slim

# Set the working directory
WORKDIR /app

# Copy the project files into the image
COPY target/*.jar app.jar

# Expose the port used by the application
EXPOSE 8080

# Command to run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
```
