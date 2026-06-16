BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Приемщик, 1=Мастер, 2=Старший мастер
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Customers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    phone text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- постоянный клиент -> скидка 5%
    CONSTRAINT "Customers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Equipments"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "customerId" integer NOT NULL,
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    serial_number text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "Equipments_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Services"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0, -- прайс-лист работ
    CONSTRAINT "Services_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "SpareParts"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0,
    stock_count integer NOT NULL DEFAULT 0,
    CONSTRAINT "SpareParts_pkey" PRIMARY KEY (id)
);

-- ===== ЗАЯВКИ НА РЕМОНТ (документ + 2 вида позиций) =====

-- Документ-шапка (Заявка)
CREATE TABLE IF NOT EXISTS "Requests"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "customerId" integer NOT NULL,
    "equipmentId" integer NOT NULL,
    "employeeId" integer NOT NULL,
    request_date timestamp NOT NULL DEFAULT now(),
    malfunction_desc text COLLATE pg_catalog."default" NOT NULL,
    is_urgent boolean NOT NULL DEFAULT false, -- срочность -> доплата 20%
    status integer NOT NULL DEFAULT 0, -- enum: 0=Принята, 1=В ремонте, 2=Выполнена, 3=Выдана
    CONSTRAINT "Requests_pkey" PRIMARY KEY (id)
);

-- Позиции 1: Выполненные работы
CREATE TABLE IF NOT EXISTS "RequestServices"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "requestId" integer NOT NULL,
    "serviceId" integer NOT NULL,
    count integer NOT NULL DEFAULT 1,
    CONSTRAINT "RequestServices_pkey" PRIMARY KEY (id)
);

-- Позиции 2: Использованные запчасти
CREATE TABLE IF NOT EXISTS "RequestParts"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "requestId" integer NOT NULL,
    "partId" integer NOT NULL,
    count integer NOT NULL DEFAULT 1,
    CONSTRAINT "RequestParts_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Equipments"
    ADD CONSTRAINT equipment_customer FOREIGN KEY ("customerId")
    REFERENCES "Customers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- при удалении клиента удаляется его техника

ALTER TABLE "Requests"
    ADD CONSTRAINT request_customer FOREIGN KEY ("customerId")
    REFERENCES "Customers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Requests"
    ADD CONSTRAINT request_equipment FOREIGN KEY ("equipmentId")
    REFERENCES "Equipments" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Requests"
    ADD CONSTRAINT request_employee FOREIGN KEY ("employeeId")
    REFERENCES "Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "RequestServices"
    ADD CONSTRAINT rs_request FOREIGN KEY ("requestId")
    REFERENCES "Requests" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE "RequestServices"
    ADD CONSTRAINT rs_service FOREIGN KEY ("serviceId")
    REFERENCES "Services" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "RequestParts"
    ADD CONSTRAINT rp_request FOREIGN KEY ("requestId")
    REFERENCES "Requests" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE "RequestParts"
    ADD CONSTRAINT rp_part FOREIGN KEY ("partId")
    REFERENCES "SpareParts" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Employees" ("Name", job_title) VALUES
('Иванов И.И.', 0),
('Петров П.П.', 1),
('Смирнов С.С.', 2);

INSERT INTO "Customers" ("Name", phone, is_regular) VALUES
('Алексеев А.А.', '+37377711111', true), -- Постоянный
('Борисов Б.Б.', '+37377722222', false),
('Васильев В.В.', '+37377733333', false);

INSERT INTO "Equipments" ("customerId", "Name", serial_number) VALUES
(1, 'Ноутбук ASUS ROG', 'SN-100200300'),
(2, 'Смартфон Samsung S22', 'SM-999888777'),
(3, 'Телевизор LG', 'TV-555444333');

INSERT INTO "Services" ("Name", price) VALUES
('Диагностика', 150.00),
('Замена матрицы/экрана', 500.00),
('Чистка системы охлаждения', 300.00);

INSERT INTO "SpareParts" ("Name", price, stock_count) VALUES
('Экран Samsung S22', 2500.00, 5),
('Термопаста MX-4', 100.00, 50),
('Кулер для ноутбука', 450.00, 10);

-- Заявки
INSERT INTO "Requests" ("customerId", "equipmentId", "employeeId", malfunction_desc, is_urgent, status) VALUES
(1, 1, 2, 'Греется и выключается', false, 2), -- Выполнена (скидка 5% как постоянному)
(2, 2, 2, 'Разбит экран', true, 1),           -- В ремонте (доплата 20% за срочность)
(3, 3, 3, 'Не включается', false, 0);         -- Принята

-- Выполненные работы по заявкам
INSERT INTO "RequestServices" ("requestId", "serviceId", count) VALUES
(1, 3, 1), -- Чистка ноутбука
(2, 2, 1); -- Замена экрана на смартфоне

-- Использованные запчасти
INSERT INTO "RequestParts" ("requestId", "partId", count) VALUES
(1, 2, 1), -- Термопаста для ноутбука
(2, 1, 1); -- Экран для смартфона

COMMIT;