BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Clients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    phone text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "Clients_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Masters"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    specialization text COLLATE pg_catalog."default" NOT NULL,
    rating numeric(3,2) NOT NULL DEFAULT 5.00, -- рейтинг для расчета бонуса (>4.8)
    CONSTRAINT "Masters_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "WorkTypes"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    base_price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "WorkTypes_pkey" PRIMARY KEY (id)
);

-- ===== ЗАЯВКИ И СЧЕТА (документ + позиции + расчеты) =====

-- Документ-шапка (Заявка клиента)
CREATE TABLE IF NOT EXISTS "Requests"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "clientId" integer NOT NULL,
    "masterId" integer, -- может быть NULL, если мастер еще не назначен
    address text COLLATE pg_catalog."default" NOT NULL,
    created_at timestamp NOT NULL DEFAULT now(),
    execution_date timestamp,
    status integer NOT NULL DEFAULT 0, -- enum: 0=Новая, 1=В работе, 2=Выполнена, 3=Отменена
    CONSTRAINT "Requests_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Конкретные виды работ по заявке)
CREATE TABLE IF NOT EXISTS "RequestWorks"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "requestId" integer NOT NULL,
    "workTypeId" integer NOT NULL,
    price numeric(10,2) NOT NULL, -- фиксированная стоимость на момент заявки
    count integer NOT NULL DEFAULT 1,
    CONSTRAINT "RequestWorks_pkey" PRIMARY KEY (id)
);

-- Выставленные счета за выполненные заказы
CREATE TABLE IF NOT EXISTS "Invoices"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "requestId" integer NOT NULL,
    total_amount numeric(10,2) NOT NULL,
    issue_date timestamp NOT NULL DEFAULT now(),
    is_paid boolean NOT NULL DEFAULT false,
    CONSTRAINT "Invoices_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Requests"
    ADD CONSTRAINT request_client FOREIGN KEY ("clientId")
    REFERENCES "Clients" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Requests"
    ADD CONSTRAINT request_master FOREIGN KEY ("masterId")
    REFERENCES "Masters" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE SET NULL; -- если удалили мастера, заявка остается, но без назначенного исполнителя

ALTER TABLE "RequestWorks"
    ADD CONSTRAINT reqworks_request FOREIGN KEY ("requestId")
    REFERENCES "Requests" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили заявку -> удаляется список ее работ

ALTER TABLE "RequestWorks"
    ADD CONSTRAINT reqworks_worktype FOREIGN KEY ("workTypeId")
    REFERENCES "WorkTypes" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Invoices"
    ADD CONSTRAINT invoice_request FOREIGN KEY ("requestId")
    REFERENCES "Requests" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Clients" ("Name", phone) VALUES
('Николаев Дмитрий', '+37377712345'),
('Кузнецова Мария', '+37377754321'),
('Орлов Алексей', '+37377798765');

INSERT INTO "Masters" ("Name", specialization, rating) VALUES
('Смирнов Виктор', 'Сантехник', 4.95),  -- Высокий рейтинг, получит бонус +5%
('Григорьев Иван', 'Электрик', 4.60),   -- Обычный рейтинг
('Васильев Олег', 'Сборщик мебели', 5.00);

INSERT INTO "WorkTypes" ("Name", base_price) VALUES
('Замена смесителя', 250.00),
('Установка розетки', 150.00),
('Сборка шкафа', 800.00);

-- Заявки
INSERT INTO "Requests" ("clientId", "masterId", address, execution_date, status) VALUES
(1, 1, 'ул. Юности, 15, кв. 42', '2026-06-14 10:00:00', 2), -- Выполнена
(2, 2, 'ул. Мира, 50, кв. 11', '2026-06-16 15:00:00', 1),   -- В работе
(3, NULL, 'пер. Западный, 3', NULL, 0);                     -- Новая (мастер не назначен)

-- Виды работ в заявках
INSERT INTO "RequestWorks" ("requestId", "workTypeId", price, count) VALUES
(1, 1, 250.00, 1), -- Замена смесителя в 1-й заявке
(1, 2, 150.00, 2), -- Плюс 2 розетки в 1-й заявке (мастер-универсал)
(2, 2, 150.00, 5); -- Установка 5 розеток во 2-й заявке

-- Выставленные счета (только для выполненных заявок)
INSERT INTO "Invoices" ("requestId", total_amount, is_paid) VALUES
(1, 550.00, true); -- Счет по 1-й заявке (250 + 150*2) оплачен

COMMIT;