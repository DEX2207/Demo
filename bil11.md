-- ПРИМЕЧАНИЕ: Перед запуском скрипта убедитесь, что вы подключены к нужной БД.
-- CREATE DATABASE utility_db;

BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Бухгалтер, 1=Контролер, 2=Начальник участка
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Tenants"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_privileged boolean NOT NULL DEFAULT false, -- наличие льготы -> скидка 25%
    CONSTRAINT "Tenants_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "PersonalAccounts"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    account_number text COLLATE pg_catalog."default" NOT NULL,
    "tenantId" integer NOT NULL,
    CONSTRAINT "PersonalAccounts_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "UtilityServices"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL, -- Электроэнергия, Водоснабжение и т.д.
    tariff numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "UtilityServices_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "MeterReadings"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "accountId" integer NOT NULL,
    "serviceId" integer NOT NULL,
    reading_value numeric(10,2) NOT NULL DEFAULT 0,
    reading_date date NOT NULL,
    CONSTRAINT "MeterReadings_pkey" PRIMARY KEY (id)
);

-- ===== НАЧИСЛЕНИЯ И ПЛАТЕЖИ (документ + позиции) =====

-- Документ-шапка (Ежемесячная квитанция / Начисление)
CREATE TABLE IF NOT EXISTS "Accruals"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "accountId" integer NOT NULL,
    "employeeId" integer NOT NULL,
    billing_period date NOT NULL, -- Месяц начисления
    status_payment integer NOT NULL DEFAULT 0, -- enum: 0=Не оплачено, 1=Оплачено, 2=Просрочено
    CONSTRAINT "Accruals_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Разбивка по услугам в квитанции)
CREATE TABLE IF NOT EXISTS "AccrualItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "accrualId" integer NOT NULL, -- FK без UNIQUE: много видов услуг в одной квитанции
    "serviceId" integer NOT NULL,
    volume numeric(10,2) NOT NULL DEFAULT 0, -- объем потребления
    CONSTRAINT "AccrualItems_pkey" PRIMARY KEY (id)
);

-- Таблица платежей
CREATE TABLE IF NOT EXISTS "Payments"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "accrualId" integer NOT NULL,
    amount numeric(10,2) NOT NULL,
    payment_date timestamp NOT NULL DEFAULT now(),
    CONSTRAINT "Payments_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "PersonalAccounts"
    ADD CONSTRAINT account_tenant FOREIGN KEY ("tenantId")
    REFERENCES "Tenants" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "MeterReadings"
    ADD CONSTRAINT reading_account FOREIGN KEY ("accountId")
    REFERENCES "PersonalAccounts" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

ALTER TABLE "MeterReadings"
    ADD CONSTRAINT reading_service FOREIGN KEY ("serviceId")
    REFERENCES "UtilityServices" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Accruals"
    ADD CONSTRAINT accrual_account FOREIGN KEY ("accountId")
    REFERENCES "PersonalAccounts" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Accruals"
    ADD CONSTRAINT accrual_employee FOREIGN KEY ("employeeId")
    REFERENCES "Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "AccrualItems"
    ADD CONSTRAINT items_accrual FOREIGN KEY ("accrualId")
    REFERENCES "Accruals" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили начисление -> удалились его строки

ALTER TABLE "AccrualItems"
    ADD CONSTRAINT items_service FOREIGN KEY ("serviceId")
    REFERENCES "UtilityServices" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Payments"
    ADD CONSTRAINT payment_accrual FOREIGN KEY ("accrualId")
    REFERENCES "Accruals" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Employees" ("Name", job_title) VALUES
('Козлова Ольга Николаевна', 0),
('Федоров Петр Семенович', 1),
('Дмитриев Илья Игоревич', 2);

INSERT INTO "Tenants" ("Name", is_privileged) VALUES
('Сидоров Николай Петрович', true),  -- Льготник
('Морозова Анна Ивановна', false),
('Карпов Сергей Владимирович', false);

INSERT INTO "PersonalAccounts" (account_number, "tenantId") VALUES
('Лицевой №1001', 1),
('Лицевой №1002', 2),
('Лицевой №1003', 3);

INSERT INTO "UtilityServices" ("Name", tariff) VALUES
('Электроэнергия', 0.75),
('Холодное водоснабжение', 4.20),
('Отопление', 12.50);

-- Внесение показаний счетчиков
INSERT INTO "MeterReadings" ("accountId", "serviceId", reading_value, reading_date) VALUES
(1, 1, 150.00, '2026-06-01'),
(2, 2, 34.00, '2026-06-01'),
(3, 3, 12.00, '2026-06-01');

-- Квитанции (Начисления)
INSERT INTO "Accruals" ("accountId", "employeeId", billing_period, status_payment) VALUES
(1, 1, '2026-05-01', 1), -- Квитанция за май (Оплачена)
(2, 1, '2026-05-01', 0), -- Квитанция за май (Не оплачена)
(3, 2, '2026-05-01', 2); -- Квитанция за май (Просрочена, пойдет пеня)

-- Детализация квитанций
INSERT INTO "AccrualItems" ("accrualId", "serviceId", volume) VALUES
(1, 1, 120.00), -- В квитанции 1 посчитали свет
(1, 2, 5.00),   -- и воду
(2, 2, 8.00),   -- В квитанции 2 посчитали только воду
(3, 3, 2.50);   -- В квитанции 3 посчитали отопление

-- Платежи
INSERT INTO "Payments" ("accrualId", amount, payment_date) VALUES
(1, 111.00, '2026-06-10 11:00:00'), -- Своевременная оплата квитанции 1
(3, 45.50, '2026-06-16 15:30:00');

COMMIT;