BEGIN;

CREATE TABLE IF NOT EXISTS bil1demo."Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Кладовщик, 1=Менеджер склада, 2=Грузчик и т.д.
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil1demo."Goods"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    "Count" integer NOT NULL DEFAULT 0,
    price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Goods_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil1demo."Suppliers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "Suppliers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil1demo."Recipients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- постоянный получатель -> доп. скидка 5%
    CONSTRAINT "Recipients_pkey" PRIMARY KEY (id)
);

-- ===== ПРИХОД (документ + позиции) =====

CREATE TABLE IF NOT EXISTS bil1demo."Receipt"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "suppliersId" integer NOT NULL,
    date timestamp NOT NULL DEFAULT now(),
    CONSTRAINT "Receipt_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil1demo."ReceiptItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "receiptId" integer NOT NULL, -- FK без UNIQUE: много позиций на один документ прихода
    "goodId" integer NOT NULL,
    count integer NOT NULL,
    CONSTRAINT "ReceiptItems_pkey" PRIMARY KEY (id)
);

-- ===== ВЫДАЧА (документ + позиции) =====

CREATE TABLE IF NOT EXISTS bil1demo."Issuance"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "recipientsId" integer NOT NULL,
    "employeerId" integer NOT NULL,
    date timestamp NOT NULL DEFAULT now(),
    CONSTRAINT "Issuance_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil1demo."IssuanceItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "issuanceId" integer NOT NULL, -- FK без UNIQUE: много позиций на один документ выдачи
    "goodId" integer NOT NULL,
    count integer NOT NULL,
    CONSTRAINT "IssuanceItems_pkey" PRIMARY KEY (id)
);

-- ===== Внешние ключи =====

ALTER TABLE bil1demo."Receipt"
    ADD CONSTRAINT receipt_supplier FOREIGN KEY ("suppliersId")
    REFERENCES bil1demo."Suppliers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil1demo."ReceiptItems"
    ADD CONSTRAINT receiptitems_receipt FOREIGN KEY ("receiptId")
    REFERENCES bil1demo."Receipt" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили документ -> удаляются его позиции

ALTER TABLE bil1demo."ReceiptItems"
    ADD CONSTRAINT receiptitems_good FOREIGN KEY ("goodId")
    REFERENCES bil1demo."Goods" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil1demo."Issuance"
    ADD CONSTRAINT issuance_recipient FOREIGN KEY ("recipientsId")
    REFERENCES bil1demo."Recipients" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil1demo."Issuance"
    ADD CONSTRAINT issuance_employee FOREIGN KEY ("employeerId")
    REFERENCES bil1demo."Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil1demo."IssuanceItems"
    ADD CONSTRAINT issuanceitems_issuance FOREIGN KEY ("issuanceId")
    REFERENCES bil1demo."Issuance" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили документ -> удаляются его позиции

ALTER TABLE bil1demo."IssuanceItems"
    ADD CONSTRAINT issuanceitems_good FOREIGN KEY ("goodId")
    REFERENCES bil1demo."Goods" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== Тестовые данные =====

INSERT INTO bil1demo."Employees" ("Name", job_title) VALUES
('Иванов Иван Иванович', 0),
('Петров Петр Петрович', 1),
('Сидорова Анна Сергеевна', 2);

INSERT INTO bil1demo."Goods" ("Name", "Count", price) VALUES
('Кирпич керамический', 1000, 15.50),
('Цемент М400', 500, 320.00),
('Доска обрезная', 200, 450.00);

INSERT INTO bil1demo."Suppliers" ("Name") VALUES
('ООО СтройМатериалы'),
('ИП Кузнецов А.В.'),
('ООО ТехноСнаб');

INSERT INTO bil1demo."Recipients" ("Name", is_regular) VALUES
('ООО СтройМонтаж', true),
('ИП Романов Д.С.', false),
('ООО Ремстрой', true);

-- Документ прихода №1: от поставщика 1, два товара
INSERT INTO bil1demo."Receipt" ("suppliersId", date) VALUES
(1, '2026-05-10 09:30:00'),
(2, '2026-05-12 11:00:00'),
(3, '2026-05-14 14:20:00');

INSERT INTO bil1demo."ReceiptItems" ("receiptId", "goodId", count) VALUES
(1, 1, 500),
(1, 2, 100),
(2, 2, 200),
(3, 3, 100);

-- Документ выдачи №1: получателю 1, несколько товаров одной выдачей
INSERT INTO bil1demo."Issuance" ("recipientsId", "employeerId", date) VALUES
(1, 1, '2026-06-01 10:00:00'),
(2, 2, '2026-06-02 13:15:00'),
(3, 3, '2026-06-03 16:45:00');

INSERT INTO bil1demo."IssuanceItems" ("issuanceId", "goodId", count) VALUES
(1, 1, 50),
(1, 3, 5),
(2, 2, 30),
(3, 3, 10);

COMMIT;