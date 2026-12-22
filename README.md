# Hotel Booking System

Система бронювання номерів у готелі: REST API на Java та Spring Boot.

## Можливості

- реєстрація та вхід користувачів (JWT);
- перегляд готелів і номерів;
- керування готелями та номерами (адміністратор);
- бронювання номерів.

## Технології

Java 17, Spring Boot 3.2.0, Spring Security, Spring Data JPA, H2, Maven.

## Запуск

Потрібні JDK 17, Maven та Git.

```bash
git clone https://github.com/dariatkachenkos/control-hotel-booking-system.git
cd control-hotel-booking-system/hotel-booking-system
mvn spring-boot:run
```

Сервер: http://localhost:8080

Перевірка: http://localhost:8080/api/hotels

База даних H2 зберігається в пам’яті, тому після перезапуску дані зникають.

## Основні адреси

- `POST /api/auth/register` — реєстрація
- `POST /api/auth/login` — вхід
- `GET /api/hotels` — готелі
- `GET /api/rooms` — номери
