BEGIN;

CREATE TABLE IF NOT EXISTS bil2demo."Patients"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "BirthDate" date NOT NULL,
    "Gender" varchar(10) NOT NULL,        -- 'М' / 'Ж' (выпадающий список)
    "PolicyNumber" varchar(20) NOT NULL,  -- номер полиса
    "Address" varchar(200),
    "Phone" varchar(20) NOT NULL,
    CONSTRAINT "Patients_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil2demo."Doctors"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Specialization" varchar(100) NOT NULL, -- терапевт, ортодонт, хирург и т.д.
    "Cabinet" varchar(20) NOT NULL,
    CONSTRAINT "Doctors_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil2demo."Visits"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "PatientId" integer NOT NULL,
    "DoctorId" integer NOT NULL,
    "VisitDate" timestamp NOT NULL DEFAULT now(),
    "Diagnosis" text,              -- необязательное поле: диагноз может быть не выявлен
    "BasePrice" numeric(10,2) NOT NULL,  -- сумма, введённая врачом за приём
    "FinalPrice" numeric(10,2) NOT NULL, -- итоговая сумма после применения скидки
    CONSTRAINT "Visits_pkey" PRIMARY KEY (id)
);

ALTER TABLE bil2demo."Visits"
    ADD CONSTRAINT visits_patient FOREIGN KEY ("PatientId")
    REFERENCES bil2demo."Patients" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

ALTER TABLE bil2demo."Visits"
    ADD CONSTRAINT visits_doctor FOREIGN KEY ("DoctorId")
    REFERENCES bil2demo."Doctors" (id) MATCH SIMPLE
    ON UPDATE CASCADE
    ON DELETE RESTRICT;

-- ===== Тестовые данные =====

INSERT INTO bil2demo."Patients" ("FullName", "BirthDate", "Gender", "PolicyNumber", "Address", "Phone") VALUES
('Кузнецова Мария Олеговна', '1990-04-12', 'Ж', 'POL-0001', 'ул. Ленина, 5', '+373-777-11-22'),
('Соколов Артём Викторович', '1985-09-30', 'М', 'POL-0002', 'ул. Мира, 14', '+373-777-33-44'),
('Орлова Дарья Игоревна', '2001-01-21', 'Ж', 'POL-0003', 'ул. Гагарина, 9', '+373-777-55-66');

INSERT INTO bil2demo."Doctors" ("FullName", "Specialization", "Cabinet") VALUES
('Белоусов Сергей Анатольевич', 'Терапевт', '101'),
('Гончарук Елена Викторовна', 'Ортодонт', '102'),
('Парван Андрей Николаевич', 'Хирург', '103');

INSERT INTO bil2demo."Visits" ("PatientId", "DoctorId", "VisitDate", "Diagnosis", "BasePrice", "FinalPrice") VALUES
(1, 1, '2026-05-10 09:00:00', 'Кариес', 800.00, 800.00),
(2, 2, '2026-05-15 11:30:00', NULL, 1200.00, 1200.00),
(3, 3, '2026-06-01 14:00:00', 'Удаление зуба мудрости', 2500.00, 2500.00);

COMMIT;