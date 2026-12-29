# Split Ledger

A REST API for splitting any shared expense fairly: everyone pays for what they actually had or used, instead of dividing the total evenly.

> **Status:** early development. The project skeleton is in place; the features in the [roadmap](ROADMAP.md) are planned.

## The idea

When a group shares one bill, splitting it evenly means some people pay for things they never had. Split Ledger assigns each item on the bill to the people it was for, then works out what each person owes.

It isn't tied to one kind of business. A bill is a list of items with prices, so the same approach works for:

- **Restaurants and fast food:** meals, drinks and shared plates
- **Cinemas:** tickets, popcorn and drinks
- **Clubs and bars:** entry fees, rounds and shared bottles
- **Services:** a shared taxi, a rented court or a group booking

For example, a dinner for three:

| Item           |   Price | Who had it |
|----------------|--------:|------------|
| Pizza          | 12,00 € | Ana        |
| Burger         | 14,50 € | Boris      |
| Salad          |  9,50 € | Carla      |
| Bottle of wine | 20,00 € | Ana, Boris |
| **Total**      | **56,00 €** |        |

| Person | Owes    |
|--------|--------:|
| Ana    | 22,00 € |
| Boris  | 24,50 € |
| Carla  |  9,50 € |

An even split would have charged Carla 18,67 €.

## Built without AI coding assistance

This is a portfolio project, and I write the application code myself, without AI coding assistants. The goal is to practise designing and building a backend from scratch, and to have code that reflects my own skills and decisions.

## Tech stack

- Java 21
- Spring Boot 4 (Spring Web MVC)
- Maven

## Getting started

You need JDK 21 or newer. Maven is not required, as the project includes the Maven Wrapper.

```bash
git clone https://github.com/StoyanMihaylov99/split-ledger.git
cd split-ledger
./mvnw spring-boot:run
```

The application starts on `http://localhost:8080`. There are no endpoints yet.

On Windows, use `mvnw.cmd` instead of `./mvnw`.

## Running the tests

```bash
./mvnw test
```
