BEGIN;

-- ===== СПРАВОЧНИКИ =====

CREATE TABLE IF NOT EXISTS "Members"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    nickname text COLLATE pg_catalog."default" NOT NULL,
    phone text COLLATE pg_catalog."default",
    has_club_card boolean NOT NULL DEFAULT false, -- наличие клубной карты -> скидка 10%
    CONSTRAINT "Members_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Tariffs"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    price_per_hour numeric(10,2) NOT NULL DEFAULT 0,
    CONSTRAINT "Tariffs_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "Computers"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    pc_number text COLLATE pg_catalog."default" NOT NULL,
    zone_name text COLLATE pg_catalog."default" NOT NULL, -- Standard, VIP, BootCamp
    is_occupied boolean NOT NULL DEFAULT false, -- контроль занятости места
    CONSTRAINT "Computers_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS "BarItems"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" text COLLATE pg_catalog."default" NOT NULL,
    price numeric(10,2) NOT NULL DEFAULT 0,
    stock_count integer NOT NULL DEFAULT 0,
    CONSTRAINT "BarItems_pkey" PRIMARY KEY (id)
);

-- ===== СЕССИИ И ПОКУПКИ В БАРЕ (документ + позиции) =====

-- Документ-шапка (Игровая сессия)
CREATE TABLE IF NOT EXISTS "Sessions"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "memberId" integer NOT NULL,
    "computerId" integer NOT NULL,
    "tariffId" integer NOT NULL,
    start_time timestamp NOT NULL DEFAULT now(),
    end_time timestamp, -- пустое значение означает, что сессия еще идет
    status integer NOT NULL DEFAULT 0, -- enum: 0=Активна, 1=Завершена, 2=Пауза
    CONSTRAINT "Sessions_pkey" PRIMARY KEY (id)
);

-- Позиции документа (Продажи из бара, привязанные к сессии)
CREATE TABLE IF NOT EXISTS "SessionPurchases"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "sessionId" integer NOT NULL,
    "barItemId" integer NOT NULL,
    count integer NOT NULL DEFAULT 1,
    CONSTRAINT "SessionPurchases_pkey" PRIMARY KEY (id)
);

-- ===== ВНЕШНИЕ КЛЮЧИ =====

ALTER TABLE "Sessions"
    ADD CONSTRAINT session_member FOREIGN KEY ("memberId")
    REFERENCES "Members" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Sessions"
    ADD CONSTRAINT session_computer FOREIGN KEY ("computerId")
    REFERENCES "Computers" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "Sessions"
    ADD CONSTRAINT session_tariff FOREIGN KEY ("tariffId")
    REFERENCES "Tariffs" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE "SessionPurchases"
    ADD CONSTRAINT purchase_session FOREIGN KEY ("sessionId")
    REFERENCES "Sessions" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE CASCADE; -- удалили сессию -> удаляются и записи о покупках в ней

ALTER TABLE "SessionPurchases"
    ADD CONSTRAINT purchase_baritem FOREIGN KEY ("barItemId")
    REFERENCES "BarItems" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== ТЕСТОВЫЕ ДАННЫЕ =====

INSERT INTO "Members" (nickname, phone, has_club_card) VALUES
('ShadowFiend', '+37377711122', true),  -- Владелец карты (доп. скидка 10%)
('NoobMaster69', '+37377733344', false),
('CyberPro', '+37377755566', true);

INSERT INTO "Tariffs" ("Name", price_per_hour) VALUES
('Стандарт (Будни)', 20.00),
('VIP (Будни)', 40.00),
('Стандарт (Выходные)', 30.00);

INSERT INTO "Computers" (pc_number, zone_name, is_occupied) VALUES
('PC-01', 'Standard', false),
('PC-02', 'Standard', true), -- Занят в данный момент
('VIP-01', 'VIP', false);

INSERT INTO "BarItems" ("Name", price, stock_count) VALUES
('Энергетик RedBull 0.5', 25.00, 50),
('Чипсы Lays 90г', 20.00, 30),
('Шоколадный батончик Snickers', 15.00, 40);

-- Игровые сессии
INSERT INTO "Sessions" ("memberId", "computerId", "tariffId", start_time, end_time, status) VALUES
(1, 1, 1, '2026-06-15 14:00:00', '2026-06-15 16:00:00', 1), -- Дневная сессия (Завершена)
(2, 2, 2, '2026-06-16 19:00:00', NULL, 0),                  -- Активная сессия (Без времени окончания)
(3, 3, 2, '2026-06-15 23:30:00', '2026-06-16 06:30:00', 1); -- Ночная сессия (Завершена, попадает под скидку 40%)

-- Покупки из бара во время сессии
INSERT INTO "SessionPurchases" ("sessionId", "barItemId", count) VALUES
(1, 1, 2), -- 2 энергетика в 1-й сессии
(2, 2, 1), -- 1 пачка чипсов во 2-й сессии
(3, 1, 3); -- 3 энергетика за время ночной игры

COMMIT;