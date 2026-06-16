BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Employees"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    job_title integer NOT NULL, -- enum: 0=Официант, 1=Менеджер, 2=Шеф-повар
    CONSTRAINT "Employees_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Customers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- постоянный клиент -> доп. скидка 5%
    CONSTRAINT "Customers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "RestaurantTables"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Number" integer NOT NULL,
    capacity integer NOT NULL,
    CONSTRAINT "RestaurantTables_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Menu"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Menu_pkey" PRIMARY KEY (id)
);

-- ===== ЗАКАЗЫ (документ + позиции) =====

-- Документ-шапка (Заказ)
CREATE TABLE IF NOT EXISTS "Orders"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "customerId" integer NOT NULL,
    "tableId" integer NOT NULL,
    "employeeId" integer NOT NULL,
    date timestamp NOT NULL DEFAULT now(),
    status integer NOT NULL DEFAULT 0, -- enum: 0=Создан, 1=Готовится, 2=Выполнен, 3=Оплачен
    CONSTRAINT "Orders_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Блюда в чеке)
CREATE TABLE IF NOT EXISTS "OrderItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "orderId" integer NOT NULL, -- FK без UNIQUE: много блюд в одном заказе
    "menuId" integer NOT NULL,
    count integer NOT NULL,
    CONSTRAINT "OrderItems_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Orders"
    ADD CONSTRAINT order_customer FOREIGN KEY ("customerId")
    REFERENCES "Customers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Orders"
    ADD CONSTRAINT order_table FOREIGN KEY ("tableId")
    REFERENCES "RestaurantTables" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Orders"
    ADD CONSTRAINT order_employee FOREIGN KEY ("employeeId")
    REFERENCES "Employees" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "OrderItems"
    ADD CONSTRAINT orderitems_order FOREIGN KEY ("orderId")
    REFERENCES "Orders" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили заказ -> удаляются его позиции (блюда)

ALTER TABLE "OrderItems"
    ADD CONSTRAINT orderitems_menu FOREIGN KEY ("menuId")
    REFERENCES "Menu" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Employees" ("Name", job_title) VALUES
('Смирнова Анна', 0),
('Королев Михаил', 1),
('Зайцев Антон', 2);

INSERT INTO "Customers" ("Name", is_regular) VALUES
('Григорьев В.А.', true),
('Новикова С.П.', false),
('Макаров Д.И.', true);

INSERT INTO "RestaurantTables" ("Number", capacity) VALUES
(1, 2),
(2, 4),
(3, 6);

INSERT INTO "Menu" ("Name", price) VALUES
('Стейк из говядины', 450.00),
('Салат Цезарь', 180.00),
('Лимонад домашний', 90.00);

-- Документы заказов
INSERT INTO "Orders" ("customerId", "tableId", "employeeId", date, status) VALUES
(1, 2, 1, '2026-06-15 19:00:00', 3), -- Выполнен и оплачен
(2, 1, 1, '2026-06-16 20:30:00', 1), -- Готовится
(3, 3, 1, '2026-06-16 21:00:00', 0); -- Только создан

-- Позиции заказов (содержимое)
INSERT INTO "OrderItems" ("orderId", "menuId", count) VALUES
(1, 1, 2), -- 2 стейка в 1-м заказе
(1, 2, 2), -- 2 салата в 1-м заказе
(2, 2, 1), -- 1 салат во 2-м заказе
(2, 3, 2), -- 2 лимонада во 2-м заказе
(3, 1, 4); -- 4 стейка в 3-м заказе (сумма > 1000 для проверки скидок)

COMMIT;