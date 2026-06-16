-- ПРИМЕЧАНИЕ: Команду создания БД необходимо запустить отдельно перед основным блоком, 
-- либо предварительно создать базу данных вручную через интерфейс СУБД (например, pgAdmin).
-- CREATE DATABASE pharmacy_db;

BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Фармацевт, 1=Заведующий аптекой, 2=Провизор
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Customers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- постоянный покупатель -> доп. скидка 5%
    CONSTRAINT "Customers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Suppliers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "Suppliers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Medicines"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    category text COLLATE pg_catalog."default" NOT NULL,
    manufacturer text COLLATE pg_catalog."default" NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0,
    stock_count integer NOT NULL DEFAULT 0,
    expiration_date date NOT NULL,
    "supplierId" integer NOT NULL,
    status integer NOT NULL DEFAULT 1, -- enum: 0=Отсутствует, 1=В наличии, 2=Под заказ
    CONSTRAINT "Medicines_pkey" PRIMARY KEY (id)
);

-- ===== ПРОДАЖИ (документ + позиции) =====

-- Документ-шапка (Продажа / Чек)
CREATE TABLE IF NOT EXISTS "Sales"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "customerId" integer NOT NULL,
    "employeeId" integer NOT NULL,
    date timestamp NOT NULL DEFAULT now(),
    CONSTRAINT "Sales_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Конкретные препараты в чеке)
CREATE TABLE IF NOT EXISTS "SalesItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "saleId" integer NOT NULL, -- FK без UNIQUE: много позиций лекарств на один чек
    "medicineId" integer NOT NULL,
    count integer NOT NULL,
    CONSTRAINT "SalesItems_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Medicines"
    ADD CONSTRAINT medicine_supplier FOREIGN KEY ("supplierId")
    REFERENCES "Suppliers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Sales"
    ADD CONSTRAINT sale_customer FOREIGN KEY ("customerId")
    REFERENCES "Customers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Sales"
    ADD CONSTRAINT sale_employee FOREIGN KEY ("employeeId")
    REFERENCES "Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "SalesItems"
    ADD CONSTRAINT salesitems_sale FOREIGN KEY ("saleId")
    REFERENCES "Sales" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили чек -> удаляются его позиции

ALTER TABLE "SalesItems"
    ADD CONSTRAINT salesitems_medicine FOREIGN KEY ("medicineId")
    REFERENCES "Medicines" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Employees" ("Name", job_title) VALUES
('Петрова Мария Сергеевна', 0),
('Васильев Игорь Владимирович', 1),
('Николаева Елена Алексеевна', 2);

INSERT INTO "Suppliers" ("Name") VALUES
('ФармСтандарт Опт'),
('Протек-Дистрибьюция'),
('Катрен Плюс');

INSERT INTO "Customers" ("Name", is_regular) VALUES
('Соловьев А.П.', true),
('Лисицына О.В.', false),
('Кузнецов С.М.', true);

INSERT INTO "Medicines" ("Name", category, manufacturer, price, stock_count, expiration_date, "supplierId", status) VALUES
('Парацетамол 500мг', 'Жаропонижающие', 'Фармстандарт', 50.00, 200, '2028-12-01', 1, 1),
('Амоксициллин 500мг', 'Антибиотики', 'Биохимик', 120.00, 50, '2027-06-15', 2, 1),
('Ибупрофен 400мг', 'Обезболивающие', 'Озон Фарм', 85.00, 150, '2028-03-20', 3, 1);

-- Документы продаж
INSERT INTO "Sales" ("customerId", "employeeId", date) VALUES
(1, 1, '2026-06-10 10:15:00'),
(2, 1, '2026-06-11 14:30:00'),
(3, 3, '2026-06-12 18:45:00');

-- Позиции продаж (содержимое чеков)
INSERT INTO "SalesItems" ("saleId", "medicineId", count) VALUES
(1, 1, 3),  -- Чек 1
(1, 3, 2),  -- Чек 1
(2, 2, 10), -- Чек 2 (крупная покупка на сумму > 500 или > 1500 для проверки скидок)
(3, 3, 1);  -- Чек 3

COMMIT;