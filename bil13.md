BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Customers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    phone text COLLATE pg_catalog."default" NOT NULL,
    is_regular boolean NOT NULL DEFAULT false, -- повторный клиент -> доп. скидка 5%
    CONSTRAINT "Customers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Venues"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    address text COLLATE pg_catalog."default",
    rental_price numeric(10,2) NOT NULL DEFAULT 0, -- стоимость аренды площадки
    CONSTRAINT "Venues_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Contractors"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    specialization text COLLATE pg_catalog."default" NOT NULL, -- фотограф, декоратор, кейтеринг и т.д.
    CONSTRAINT "Contractors_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Services"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    "contractorId" integer NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Services_pkey" PRIMARY KEY (id)
);

-- ===== МЕРОПРИЯТИЯ И СМЕТА (документ + позиции) =====

-- Документ-шапка (Мероприятие)
CREATE TABLE IF NOT EXISTS "Events"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "eventName" text COLLATE pg_catalog."default" NOT NULL,
    "customerId" integer NOT NULL,
    "venueId" integer NOT NULL,
    budget numeric(10,2) NOT NULL DEFAULT 0, -- запланированный бюджет
    contract_date date NOT NULL DEFAULT CURRENT_DATE, -- дата договора для расчета раннего бронирования
    event_date timestamp NOT NULL, -- дата проведения
    preparation_stage integer NOT NULL DEFAULT 0, -- enum: 0=Планирование, 1=Подготовка, 2=Готово
    payment_status integer NOT NULL DEFAULT 0, -- enum: 0=Не оплачено, 1=Предоплата, 2=Оплачено
    CONSTRAINT "Events_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Смета: заказанные услуги подрядчиков)
CREATE TABLE IF NOT EXISTS "EventEstimates"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "eventId" integer NOT NULL, -- FK без UNIQUE: много услуг на одно мероприятие
    "serviceId" integer NOT NULL,
    count integer NOT NULL DEFAULT 1,
    CONSTRAINT "EventEstimates_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Services"
    ADD CONSTRAINT service_contractor FOREIGN KEY ("contractorId")
    REFERENCES "Contractors" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Events"
    ADD CONSTRAINT event_customer FOREIGN KEY ("customerId")
    REFERENCES "Customers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Events"
    ADD CONSTRAINT event_venue FOREIGN KEY ("venueId")
    REFERENCES "Venues" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "EventEstimates"
    ADD CONSTRAINT estimate_event FOREIGN KEY ("eventId")
    REFERENCES "Events" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- отменили/удалили мероприятие -> удалилась смета

ALTER TABLE "EventEstimates"
    ADD CONSTRAINT estimate_service FOREIGN KEY ("serviceId")
    REFERENCES "Services" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Customers" ("Name", phone, is_regular) VALUES
('Смирнова Елизавета', '+37377700001', true), -- Повторный клиент
('Иванов Максим', '+37377700002', false),
('ООО "Вектор"', '+37377700003', true);

INSERT INTO "Venues" ("Name", address, rental_price) VALUES
('Ресторан "Корона"', 'ул. Ленина, 10', 5000.00),
('Загородный клуб "Лес"', 'с. Терновка', 15000.00),
('Банкетный зал "Grand"', 'ул. Свердлова, 5', 8000.00);

INSERT INTO "Contractors" ("Name", specialization) VALUES
('Студия декора "Арт"', 'Декорирование'),
('Кейтеринг "Вкус"', 'Питание'),
('Игорь Фокусов', 'Ведущий');

INSERT INTO "Services" ("Name", "contractorId", price) VALUES
('Оформление зала цветами', 1, 3000.00),
('Фотозона', 1, 1500.00),
('Фуршет на 50 человек', 2, 10000.00),
('Проведение программы (6 часов)', 3, 4000.00);

-- Мероприятия (Events)
INSERT INTO "Events" ("eventName", "customerId", "venueId", budget, contract_date, event_date, preparation_stage, payment_status) VALUES
('Свадьба Смирновых', 1, 2, 50000.00, '2026-03-01', '2026-06-25 14:00:00', 1, 1), -- Раннее бронирование (>2 мес), Предоплата
('Юбилей Максима', 2, 1, 15000.00, '2026-06-01', '2026-06-20 18:00:00', 2, 2), -- Менее 2 мес, Оплачено
('Корпоратив компании Вектор', 3, 3, 30000.00, '2026-05-15', '2026-08-10 16:00:00', 0, 0); -- Не оплачено

-- Смета мероприятий (EventEstimates)
INSERT INTO "EventEstimates" ("eventId", "serviceId", count) VALUES
(1, 1, 1), -- Свадьба: Оформление зала
(1, 3, 1), -- Свадьба: Фуршет
(1, 4, 1), -- Свадьба: Ведущий
(2, 2, 1), -- Юбилей: Фотозона
(3, 3, 2), -- Корпоратив: Фуршет (x2, на 100 человек)
(3, 4, 1); -- Корпоратив: Ведущий

COMMIT;