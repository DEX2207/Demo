BEGIN;

CREATE TABLE IF NOT EXISTS bil5demo."Clients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    CONSTRAINT "Clients_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil5demo."Masters"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Specialization" varchar(100) NOT NULL, -- парикмахер, мастер маникюра, косметолог
    "Phone" varchar(20),
    CONSTRAINT "Masters_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil5demo."Services"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" varchar(150) NOT NULL,
    "Price" numeric(10,2) NOT NULL,
    "DurationMinutes" integer NOT NULL DEFAULT 30,
    CONSTRAINT "Services_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil5demo."Materials"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" varchar(150) NOT NULL,
    "Unit" varchar(20) NOT NULL,      -- мл, г, шт.
    "PricePerUnit" numeric(10,2) NOT NULL,
    "StockQuantity" numeric(10,2) NOT NULL DEFAULT 0, -- остаток на складе
    CONSTRAINT "Materials_pkey" PRIMARY KEY (id)
);

-- норма расхода материала на услугу (рецептура)
CREATE TABLE IF NOT EXISTS bil5demo."ServiceMaterials"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "ServiceId" integer NOT NULL,
    "MaterialId" integer NOT NULL,
    "Quantity" numeric(10,2) NOT NULL, -- норма расхода на одну услугу
    CONSTRAINT "ServiceMaterials_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil5demo."Appointments"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "ClientId" integer NOT NULL,
    "MasterId" integer NOT NULL,
    "ServiceId" integer NOT NULL,
    "Date" timestamp NOT NULL DEFAULT now(),
    "Status" varchar(30) NOT NULL DEFAULT 'Запланирована', -- Запланирована, Выполнена, Отменена
    "FinalPrice" numeric(10,2),
    CONSTRAINT "Appointments_pkey" PRIMARY KEY (id)
);

-- ===== Внешние ключи =====

ALTER TABLE bil5demo."ServiceMaterials"
    ADD CONSTRAINT svcmat_service FOREIGN KEY ("ServiceId")
    REFERENCES bil5demo."Services" (id) ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE bil5demo."ServiceMaterials"
    ADD CONSTRAINT svcmat_material FOREIGN KEY ("MaterialId")
    REFERENCES bil5demo."Materials" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil5demo."Appointments"
    ADD CONSTRAINT appt_client FOREIGN KEY ("ClientId")
    REFERENCES bil5demo."Clients" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil5demo."Appointments"
    ADD CONSTRAINT appt_master FOREIGN KEY ("MasterId")
    REFERENCES bil5demo."Masters" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil5demo."Appointments"
    ADD CONSTRAINT appt_service FOREIGN KEY ("ServiceId")
    REFERENCES bil5demo."Services" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

-- ===== Тестовые данные =====

INSERT INTO bil5demo."Clients" ("FullName", "Phone") VALUES
('Никитина Валерия Олеговна', '+373-777-14-25'),
('Барбэрос Кристина Васильевна', '+373-777-36-47'),
('Граур Виктория Степановна', '+373-777-58-69');

INSERT INTO bil5demo."Masters" ("FullName", "Specialization", "Phone") VALUES
('Дашевская Ирина Петровна', 'Парикмахер-колорист', '+373-777-70-81'),
('Чеботарь Алина Игоревна', 'Мастер маникюра', '+373-777-92-03'),
('Руснак Виолетта Андреевна', 'Косметолог', '+373-777-14-25');

INSERT INTO bil5demo."Services" ("Name", "Price", "DurationMinutes") VALUES
('Окрашивание волос', 800.00, 120),
('Маникюр с покрытием гель-лак', 350.00, 90),
('Чистка лица', 500.00, 60);

INSERT INTO bil5demo."Materials" ("Name", "Unit", "PricePerUnit", "StockQuantity") VALUES
('Краска для волос', 'г', 2.50, 1000),
('Гель-лак', 'мл', 15.00, 500),
('Очищающий гель для лица', 'мл', 8.00, 800);

INSERT INTO bil5demo."ServiceMaterials" ("ServiceId", "MaterialId", "Quantity") VALUES
(1, 1, 50),
(2, 2, 10),
(3, 3, 20);

INSERT INTO bil5demo."Appointments" ("ClientId", "MasterId", "ServiceId", "Date", "Status", "FinalPrice") VALUES
(1, 1, 1, '2026-06-05 10:00:00', 'Выполнена', 800.00),
(2, 2, 2, '2026-06-08 13:00:00', 'Выполнена', 350.00),
(3, 3, 3, '2026-06-15 16:00:00', 'Запланирована', NULL);

COMMIT;