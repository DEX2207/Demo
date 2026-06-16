BEGIN;

CREATE SCHEMA IF NOT EXISTS bil7demo;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS bil7demo."Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Кассир, 1=Менеджер зала, 2=Администратор
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil7demo."Clients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- постоянный клиент -> доп. скидка 5%
    CONSTRAINT "Clients_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil7demo."Movies"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Title" text COLLATE pg_catalog."default" NOT NULL,
    duration integer NOT NULL, -- продолжительность в минутах
    CONSTRAINT "Movies_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil7demo."Halls"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    capacity integer NOT NULL,
    CONSTRAINT "Halls_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil7demo."Sessions"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "movieId" integer NOT NULL,
    "hallId" integer NOT NULL,
    datetime timestamp NOT NULL,
    base_price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Sessions_pkey" PRIMARY KEY (id)
);

-- ===== БРОНИРОВАНИЯ И ПРОДАЖИ (документ + позиции) =====

-- Документ-шапка (Бронирование/Чек)
CREATE TABLE IF NOT EXISTS bil7demo."Bookings"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "clientId" integer NOT NULL,
    "employeeId" integer NOT NULL,
    date timestamp NOT NULL DEFAULT now(),
    status integer NOT NULL DEFAULT 0, -- 0=Забронировано, 1=Продано, 2=Отменено
    CONSTRAINT "Bookings_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Конкретные билеты/места)
CREATE TABLE IF NOT EXISTS bil7demo."Tickets"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "bookingId" integer NOT NULL, -- FK без UNIQUE: много билетов в одном чеке/брони
    "sessionId" integer NOT NULL,
    row_num integer NOT NULL,
    seat_num integer NOT NULL,
    CONSTRAINT "Tickets_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE bil7demo."Sessions"
    ADD CONSTRAINT session_movie FOREIGN KEY ("movieId")
    REFERENCES bil7demo."Movies" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE bil7demo."Sessions"
    ADD CONSTRAINT session_hall FOREIGN KEY ("hallId")
    REFERENCES bil7demo."Halls" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE bil7demo."Bookings"
    ADD CONSTRAINT booking_client FOREIGN KEY ("clientId")
    REFERENCES bil7demo."Clients" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil7demo."Bookings"
    ADD CONSTRAINT booking_employee FOREIGN KEY ("employeeId")
    REFERENCES bil7demo."Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil7demo."Tickets"
    ADD CONSTRAINT ticket_booking FOREIGN KEY ("bookingId")
    REFERENCES bil7demo."Bookings" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили бронь/чек -> удаляются и билеты в нем

ALTER TABLE bil7demo."Tickets"
    ADD CONSTRAINT ticket_session FOREIGN KEY ("sessionId")
    REFERENCES bil7demo."Sessions" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO bil7demo."Employees" ("Name", job_title) VALUES
('Смирнов Алексей Игоревич', 0),
('Васильева Елена Петровна', 1),
('Козлов Дмитрий Сергеевич', 2);

INSERT INTO bil7demo."Clients" ("Name", is_regular) VALUES
('Иванов И.И.', true),
('Петров П.П.', false),
('Сидорова А.С.', true);

INSERT INTO bil7demo."Movies" ("Title", duration) VALUES
('Интерстеллар', 169),
('Дюна: Часть вторая', 166),
('Кот в сапогах', 102);

INSERT INTO bil7demo."Halls" ("Name", capacity) VALUES
('Зал 1 (IMAX)', 150),
('Зал 2 (VIP)', 30),
('Зал 3 (Стандарт)', 100);

-- Сеансы
INSERT INTO bil7demo."Sessions" ("movieId", "hallId", datetime, base_price) VALUES
(1, 1, '2026-06-20 18:00:00', 60.00),
(2, 2, '2026-06-20 20:00:00', 100.00),
(3, 3, '2026-06-21 10:00:00', 40.00);

-- Документы продаж/брони
INSERT INTO bil7demo."Bookings" ("clientId", "employeeId", date, status) VALUES
(1, 1, '2026-06-15 12:30:00', 1), -- Продано клиенту 1
(2, 2, '2026-06-16 14:15:00', 0), -- Забронировано клиентом 2
(3, 1, '2026-06-17 10:00:00', 1); -- Продано клиенту 3

-- Билеты (привязка к сеансам и чекам/броням)
INSERT INTO bil7demo."Tickets" ("bookingId", "sessionId", row_num, seat_num) VALUES
(1, 1, 5, 12), -- Клиент 1 купил 3 билета на 1-й сеанс
(1, 1, 5, 13),
(1, 1, 5, 14),
(2, 2, 1, 1),  -- Клиент 2 забронировал 2 билета на 2-й сеанс
(2, 2, 1, 2),
(3, 3, 10, 5); -- Клиент 3 купил 1 билет на 3-й сеанс

COMMIT; 