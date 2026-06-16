BEGIN;

CREATE TABLE IF NOT EXISTS bil4demo."Clients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    CONSTRAINT "Clients_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil4demo."Couriers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    CONSTRAINT "Couriers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil4demo."Orders"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "ClientId" integer NOT NULL,
    "CourierId" integer,                  -- может быть не назначен сразу при оформлении
    "DeliveryAddress" varchar(200) NOT NULL,
    "OrderDate" timestamp NOT NULL DEFAULT now(),
    "DeliveryDate" timestamp,              -- заполняется при выполнении доставки
    "Status" varchar(30) NOT NULL DEFAULT 'Новый', -- Новый, В пути, Доставлен, Отменен
    CONSTRAINT "Orders_pkey" PRIMARY KEY (id)
);

ALTER TABLE bil4demo."Orders"
    ADD CONSTRAINT orders_client FOREIGN KEY ("ClientId")
    REFERENCES bil4demo."Clients" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil4demo."Orders"
    ADD CONSTRAINT orders_courier FOREIGN KEY ("CourierId")
    REFERENCES bil4demo."Couriers" (id) ON UPDATE CASCADE ON DELETE SET NULL;

-- ===== Тестовые данные =====

INSERT INTO bil4demo."Clients" ("FullName", "Phone") VALUES
('Морозова Ксения Андреевна', '+373-777-12-34'),
('Тимофеев Олег Викторович', '+373-777-56-78'),
('Бурлак Анастасия Игоревна', '+373-777-90-12');

INSERT INTO bil4demo."Couriers" ("FullName", "Phone") VALUES
('Гриценко Павел Сергеевич', '+373-777-21-43'),
('Лунгу Виктор Александрович', '+373-777-65-87'),
('Стоянов Никита Романович', '+373-777-09-21');

INSERT INTO bil4demo."Orders" ("ClientId", "CourierId", "DeliveryAddress", "OrderDate", "DeliveryDate", "Status") VALUES
(1, 1, 'ул. Мира, 22, кв. 5', '2026-06-10 09:00:00', '2026-06-10 10:30:00', 'Доставлен'),
(2, 2, 'ул. Гагарина, 7', '2026-06-12 14:00:00', NULL, 'В пути'),
(3, 1, 'ул. Ленина, 18, кв. 12', '2026-06-14 11:00:00', '2026-06-14 12:15:00', 'Доставлен');

COMMIT;