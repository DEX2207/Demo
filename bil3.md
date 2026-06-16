BEGIN;

CREATE TABLE IF NOT EXISTS bil3demo."Owners"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    "Address" varchar(200),
    CONSTRAINT "Owners_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Animals"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "OwnerId" integer NOT NULL,
    "Name" varchar(100) NOT NULL,        -- кличка
    "Species" varchar(50) NOT NULL,      -- вид: кошка, собака, попугай...
    "Breed" varchar(100),                -- порода
    "Gender" varchar(10) NOT NULL,
    "BirthDate" date,
    CONSTRAINT "Animals_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Doctors"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20),
    CONSTRAINT "Doctors_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Services"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" varchar(150) NOT NULL,
    "Price" numeric(10,2) NOT NULL,
    CONSTRAINT "Services_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Medications"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Name" varchar(150) NOT NULL,
    "Price" numeric(10,2) NOT NULL,
    CONSTRAINT "Medications_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Vaccinations"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "AnimalId" integer NOT NULL,
    "VaccineName" varchar(150) NOT NULL,
    "Date" date NOT NULL,
    CONSTRAINT "Vaccinations_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil3demo."Appointments"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "AnimalId" integer NOT NULL,
    "DoctorId" integer NOT NULL,
    "Date" timestamp NOT NULL DEFAULT now(),
    "Diagnosis" text,
    "Treatment" text,
    "IsRegularClient" boolean NOT NULL DEFAULT false, -- для доп. скидки 5%
    "FinalPrice" numeric(10,2),
    CONSTRAINT "Appointments_pkey" PRIMARY KEY (id)
);

-- позиции приёма: услуги, оказанные в рамках одного визита (много услуг на один приём)
CREATE TABLE IF NOT EXISTS bil3demo."AppointmentServices"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "AppointmentId" integer NOT NULL,
    "ServiceId" integer NOT NULL,
    CONSTRAINT "AppointmentServices_pkey" PRIMARY KEY (id)
);

-- использованные медикаменты в рамках приёма (много медикаментов на один приём)
CREATE TABLE IF NOT EXISTS bil3demo."AppointmentMedications"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "AppointmentId" integer NOT NULL,
    "MedicationId" integer NOT NULL,
    "Quantity" integer NOT NULL DEFAULT 1,
    CONSTRAINT "AppointmentMedications_pkey" PRIMARY KEY (id)
);

-- ===== Внешние ключи =====

ALTER TABLE bil3demo."Animals"
    ADD CONSTRAINT animals_owner FOREIGN KEY ("OwnerId")
    REFERENCES bil3demo."Owners" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil3demo."Vaccinations"
    ADD CONSTRAINT vaccinations_animal FOREIGN KEY ("AnimalId")
    REFERENCES bil3demo."Animals" (id) ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE bil3demo."Appointments"
    ADD CONSTRAINT appointments_animal FOREIGN KEY ("AnimalId")
    REFERENCES bil3demo."Animals" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil3demo."Appointments"
    ADD CONSTRAINT appointments_doctor FOREIGN KEY ("DoctorId")
    REFERENCES bil3demo."Doctors" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil3demo."AppointmentServices"
    ADD CONSTRAINT appservices_appointment FOREIGN KEY ("AppointmentId")
    REFERENCES bil3demo."Appointments" (id) ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE bil3demo."AppointmentServices"
    ADD CONSTRAINT appservices_service FOREIGN KEY ("ServiceId")
    REFERENCES bil3demo."Services" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil3demo."AppointmentMedications"
    ADD CONSTRAINT appmeds_appointment FOREIGN KEY ("AppointmentId")
    REFERENCES bil3demo."Appointments" (id) ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE bil3demo."AppointmentMedications"
    ADD CONSTRAINT appmeds_medication FOREIGN KEY ("MedicationId")
    REFERENCES bil3demo."Medications" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

-- ===== Тестовые данные =====

INSERT INTO bil3demo."Owners" ("FullName", "Phone", "Address") VALUES
('Кравченко Ольга Петровна', '+373-777-10-20', 'ул. Лазо, 3'),
('Драгунов Илья Сергеевич', '+373-777-30-40', 'ул. Юности, 8'),
('Малаху Татьяна Ивановна', '+373-777-50-60', 'ул. Шевченко, 12');

INSERT INTO bil3demo."Animals" ("OwnerId", "Name", "Species", "Breed", "Gender", "BirthDate") VALUES
(1, 'Барсик', 'Кот', 'Британская', 'М', '2021-03-15'),
(2, 'Рекс', 'Собака', 'Овчарка', 'М', '2019-07-01'),
(3, 'Кеша', 'Попугай', 'Волнистый', 'Ж', '2022-01-10');

INSERT INTO bil3demo."Doctors" ("FullName", "Phone") VALUES
('Белоус Евгений Геннадьевич', '+373-777-70-80'),
('Парван Елена Николаевна', '+373-777-90-00'),
('Гончарук Дмитрий Олегович', '+373-777-11-33');

INSERT INTO bil3demo."Services" ("Name", "Price") VALUES
('Осмотр терапевта', 250.00),
('Вакцинация', 400.00),
('Чистка зубов', 600.00);

INSERT INTO bil3demo."Medications" ("Name", "Price") VALUES
('Антибиотик "Амоксициллин"', 150.00),
('Витаминный комплекс', 90.00),
('Антигельминтное средство', 120.00);

INSERT INTO bil3demo."Vaccinations" ("AnimalId", "VaccineName", "Date") VALUES
(1, 'Рабивак', '2025-09-01'),
(2, 'Нобивак DHPPi', '2025-10-15'),
(3, 'Колумбовак', '2025-11-20');

INSERT INTO bil3demo."Appointments" ("AnimalId", "DoctorId", "Date", "Diagnosis", "Treatment", "IsRegularClient", "FinalPrice") VALUES
(1, 1, '2026-05-05 10:00:00', 'Профилактический осмотр', 'Без отклонений', true, 250.00),
(2, 2, '2026-05-20 13:30:00', 'Воспаление десен', 'Чистка зубов, курс антибиотика', false, 690.00),
(3, 3, '2026-06-02 09:15:00', NULL, 'Плановая вакцинация', true, 380.00);

INSERT INTO bil3demo."AppointmentServices" ("AppointmentId", "ServiceId") VALUES
(1, 1),
(2, 3),
(3, 2);

INSERT INTO bil3demo."AppointmentMedications" ("AppointmentId", "MedicationId", "Quantity") VALUES
(2, 1, 1);

COMMIT;