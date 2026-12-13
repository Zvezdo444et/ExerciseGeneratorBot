# ExerciseGeneratorBot

**English** | [Русский](README.ru.md)

![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Telegram%20Bots-green?style=flat-square)

A Telegram bot for managing a library of physical exercises. Its main thing: you tell it how many matches you lost, and it generates a random set of exercises with a random number of repetitions — basically a way to gamify a workout.

## Features

- **Exercise library:** view the full list of available exercises.
- **Content management:** add, edit and delete exercises (password protected).
- **Workout generator:** takes the number of defeats and generates a random list of exercises with random repetitions.
- **JSON storage:** no database to set up — everything is stored in local files, with separate files per language (`exercises_ru.json`, `exercises_en.json`), so new locales are easy to add.
- **In-memory caching:** exercises are kept in memory, so they are retrieved fast and the disk is not hammered.
- **Languages:** full localization of the UI and the exercise databases — Russian and English out of the box.

## Bot commands

| Command | Description |
| :--- | :--- |
| `/start` | Launch the bot and greet it |
| `/help` | List all available commands |
| `/getAll` | Show all exercises in the database |
| `/addExr` | Add a new exercise (password required) |
| `/editExr` | Change the name or description of an existing exercise (password required) |
| `/delExr` | Delete an exercise by ID (password required) |
| `/getExr` | Get a random workout based on the number of defeats |
| `/set_ru` | Switch the language to Russian |
| `/set_en` | Switch the language to English |

## Project structure

- `service/` — core logic, caching and Telegram API interaction
- `model/` — data structures for exercises and language settings
- `config/` — bot configuration and initialization
- `resources/messages_*.properties` — all UI strings, for easy translation

## Setup

1. Clone the project into your folder.
2. In `src/main/resources`, rename `application.properties.example` to `application.properties`.
3. In `application.properties`, put your bot token and bot name.
4. Build and run it (Java 17+):

```bash
mvn package
java -jar target/*.jar
```

Stack: Java 17+ · Spring Boot · Telegram Bots Spring Boot Starter · Jackson (JSON files) · Maven
