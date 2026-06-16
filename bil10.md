BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Drivers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "Drivers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Vehicles"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "RegNumber" text COLLATE pg_catalog."default" NOT NULL,
    capacity integer NOT NULL,
    CONSTRAINT "Vehicles_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Routes"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "RouteNumber" text COLLATE pg_catalog."default" NOT NULL,
    "StartPoint" text COLLATE pg_catalog."default" NOT NULL,
    "EndPoint" text COLLATE pg_catalog."default" NOT NULL,
    base_price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Routes_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Schedules"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "routeId" integer NOT NULL,
    departure_time time without time zone NOT NULL,
    arrival_time time without time zone NOT NULL,
    CONSTRAINT "Schedules_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Passengers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_beneficiary boolean NOT NULL DEFAULT false, -- льготник (скидка 50%)
    is_regular boolean NOT NULL DEFAULT false,     -- постоянный (скидка 10%)
    has_monthly_pass boolean NOT NULL DEFAULT false, -- проездной (скидка 15%)
    CONSTRAINT "Passengers_pkey" PRIMARY KEY (id)
);

-- ===== РЕЙСЫ И БИЛЕТЫ (документ + позиции) =====

-- Документ-шапка (Конкретный рейс в определенную дату)
CREATE TABLE IF NOT EXISTS "Trips"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "routeId" integer NOT NULL,
    "vehicleId" integer NOT NULL,
    "driverId" integer NOT NULL,
    trip_date date NOT NULL,
    departure_time time without time zone NOT NULL,
    arrival_time time without time zone NOT NULL,
    status integer NOT NULL DEFAULT 0, -- enum: 0=Запланирован, 1=Выполняется, 2=Завершен, 3=Отменен
    CONSTRAINT "Trips_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Проданные билеты на рейс)
CREATE TABLE IF NOT EXISTS "Tickets"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "tripId" integer NOT NULL, -- FK без UNIQUE: много билетов на один рейс
    "passengerId" integer NOT NULL,
    purchase_datetime timestamp NOT NULL DEFAULT now(),
    CONSTRAINT "Tickets_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Schedules"
    ADD CONSTRAINT schedule_route FOREIGN KEY ("routeId")
    REFERENCES "Routes" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE "Trips"
    ADD CONSTRAINT trip_route FOREIGN KEY ("routeId")
    REFERENCES "Routes" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Trips"
    ADD CONSTRAINT trip_vehicle FOREIGN KEY ("vehicleId")
    REFERENCES "Vehicles" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Trips"
    ADD CONSTRAINT trip_driver FOREIGN KEY ("driverId")
    REFERENCES "Drivers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Tickets"
    ADD CONSTRAINT ticket_trip FOREIGN KEY ("tripId")
    REFERENCES "Trips" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- отменили/удалили рейс -> удаляются билеты

ALTER TABLE "Tickets"
    ADD CONSTRAINT ticket_passenger FOREIGN KEY ("passengerId")
    REFERENCES "Passengers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Drivers" ("Name") VALUES
('Иванов Сергей Петрович'),
('Смирнов Алексей Викторович'),
('Козлов Дмитрий Иванович');

INSERT INTO "Vehicles" ("RegNumber", capacity) VALUES
('T123AA', 40),
('T456BB', 20),
('T789CC', 50);

INSERT INTO "Routes" ("RouteNumber", "StartPoint", "EndPoint", base_price) VALUES
('101', 'Автовокзал Тирасполь', 'Бендеры', 15.00),
('205', 'Тирасполь', 'Григориополь', 45.00),
('300', 'Тирасполь', 'Рыбница', 120.00);

INSERT INTO "Schedules" ("routeId", departure_time, arrival_time) VALUES
(1, '08:00:00', '08:45:00'),
(2, '10:30:00', '11:40:00'),
(3, '14:00:00', '16:30:00');

INSERT INTO "Passengers" ("Name", is_beneficiary, is_regular, has_monthly_pass) VALUES
('Пенсионеров В.И.', true, false, false), -- Льготник
('Студентова А.М.', false, true, true),   -- Постоянный с проездным
('Обычный О.О.', false, false, false);    -- Без скидок

-- Рейсы (Trips)
INSERT INTO "Trips" ("routeId", "vehicleId", "driverId", trip_date, departure_time, arrival_time, status) VALUES
(1, 1, 1, '2026-06-20', '08:00:00', '08:45:00', 2), -- Завершен
(2, 2, 2, '2026-06-21', '10:30:00', '11:40:00', 0), -- Запланирован
(3, 3, 3, '2026-06-21', '14:00:00', '16:30:00', 0); -- Запланирован

-- Билеты на рейсы (Tickets)
INSERT INTO "Tickets" ("tripId", "passengerId", purchase_datetime) VALUES
(1, 1, '2026-06-18 10:15:00'), -- Билет на завершенный рейс
(1, 2, '2026-06-19 12:00:00'),
(2, 3, '2026-06-20 09:30:00'), -- Билет на запланированный рейс
(3, 1, '2026-06-20 14:10:00');

COMMIT;