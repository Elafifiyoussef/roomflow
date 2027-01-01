# Client brief

> We need a simple way for students and staff to book rooms on campus. Today
> rooms get double-booked all the time and nobody knows who has a room.
> People should be able to see what is free, book it, and cancel if their plans
> change. Some rooms are special and not everyone should be able to book
> them. It has to be easy to use.

## Project limits (from the course handout)

- **Scope:** about 4 to 6 user stories, for example viewing rooms and their free slots, booking a slot, preventing
  double bookings, cancelling, and one rule for restricted rooms.
- **Interface:** server-rendered pages with Spring MVC and Thymeleaf.
- **Storage:** the embedded H2 database.
- **Stack:** Java 21, Spring Boot with Spring Web, Thymeleaf, Spring Data JPA, Validation and H2, built with Maven.
  Tests use JUnit 5 and Spring Boot's test support (MockMvc).
- **Code layout:** by feature (for example room, booking), not by technical layer.
- **Out of scope:** real user accounts and passwords (use a simple user switcher), deployment, payments, mobile apps,
  polished design.
