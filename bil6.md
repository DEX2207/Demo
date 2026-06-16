BEGIN;

CREATE TABLE IF NOT EXISTS bil6demo."Students"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    "BirthDate" date NOT NULL,
    "IsStudent" boolean NOT NULL DEFAULT false, -- статус "студент/учащийся" -> доп. скидка 5%
    "FamilyId" integer,                          -- ученики с одинаковым FamilyId считаются членами одной семьи
    CONSTRAINT "Students_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil6demo."Instructors"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "FullName" varchar(150) NOT NULL,
    "Phone" varchar(20) NOT NULL,
    "DrivingExperience" integer NOT NULL DEFAULT 0, -- стаж вождения, лет
    CONSTRAINT "Instructors_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil6demo."Cars"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Brand" varchar(100) NOT NULL,
    "Model" varchar(100) NOT NULL,
    "Mileage" integer NOT NULL DEFAULT 0,
    "Transmission" varchar(20) NOT NULL, -- 'Механика' / 'Автомат'
    CONSTRAINT "Cars_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil6demo."Courses"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "Category" varchar(50) NOT NULL,  -- категория обучения: B, A, C и т.д.
    "Price" numeric(10,2) NOT NULL,   -- базовая стоимость курса
    "DurationHours" integer NOT NULL, -- продолжительность обучения
    CONSTRAINT "Courses_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil6demo."Enrollments"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "StudentId" integer NOT NULL,
    "InstructorId" integer NOT NULL,
    "CourseId" integer NOT NULL,
    "StartDate" date NOT NULL DEFAULT now(),
    "PaidUpfront" boolean NOT NULL DEFAULT false, -- единовременная оплата полного курса -> скидка 10%
    "Status" varchar(30) NOT NULL DEFAULT 'Обучается', -- Обучается, Завершил обучение, Отчислен
    "DiscountPercent" numeric(5,2) DEFAULT 0,
    "FinalPrice" numeric(10,2),
    CONSTRAINT "Enrollments_pkey" PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS bil6demo."PracticalLessons"
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY (INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1),
    "EnrollmentId" integer NOT NULL,
    "CarId" integer NOT NULL,
    "Date" timestamp NOT NULL DEFAULT now(),
    "DurationMinutes" integer NOT NULL DEFAULT 60,
    CONSTRAINT "PracticalLessons_pkey" PRIMARY KEY (id)
);

-- ===== Внешние ключи =====

ALTER TABLE bil6demo."Students"
    ADD CONSTRAINT students_family FOREIGN KEY ("FamilyId")
    REFERENCES bil6demo."Students" (id) ON UPDATE CASCADE ON DELETE SET NULL;

ALTER TABLE bil6demo."Enrollments"
    ADD CONSTRAINT enr_student FOREIGN KEY ("StudentId")
    REFERENCES bil6demo."Students" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil6demo."Enrollments"
    ADD CONSTRAINT enr_instructor FOREIGN KEY ("InstructorId")
    REFERENCES bil6demo."Instructors" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil6demo."Enrollments"
    ADD CONSTRAINT enr_course FOREIGN KEY ("CourseId")
    REFERENCES bil6demo."Courses" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE bil6demo."PracticalLessons"
    ADD CONSTRAINT lesson_enrollment FOREIGN KEY ("EnrollmentId")
    REFERENCES bil6demo."Enrollments" (id) ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE bil6demo."PracticalLessons"
    ADD CONSTRAINT lesson_car FOREIGN KEY ("CarId")
    REFERENCES bil6demo."Cars" (id) ON UPDATE CASCADE ON DELETE RESTRICT;

-- ===== Тестовые данные =====

-- двое из них из одной семьи (FamilyId ссылается на id "главы семьи", например, друг на друга)
INSERT INTO bil6demo."Students" ("FullName", "Phone", "BirthDate", "IsStudent") VALUES
('Бузовский Денис Олегович', '+373-777-15-26', '2006-02-10', true),
('Капитан Алина Викторовна', '+373-777-37-48', '1998-08-22', false),
('Унгуряну Максим Игоревич', '+373-777-59-60', '2005-11-30', true);

-- делаем студента №2 и №3 членами одной семьи (ссылаются друг на друга через FamilyId)
UPDATE bil6demo."Students" SET "FamilyId" = 3 WHERE id = 2;
UPDATE bil6demo."Students" SET "FamilyId" = 2 WHERE id = 3;

INSERT INTO bil6demo."Instructors" ("FullName", "Phone", "DrivingExperience") VALUES
('Ткачук Сергей Васильевич', '+373-777-71-82', 12),
('Боршевич Игорь Леонидович', '+373-777-93-04', 8),
('Гуцул Виталий Андреевич', '+373-777-15-37', 5);

INSERT INTO bil6demo."Cars" ("Brand", "Model", "Mileage", "Transmission") VALUES
('Renault', 'Logan', 45000, 'Механика'),
('Toyota', 'Corolla', 32000, 'Автомат'),
('Volkswagen', 'Polo', 58000, 'Механика');

INSERT INTO bil6demo."Courses" ("Category", "Price", "DurationHours") VALUES
('B', 9500.00, 56),
('A', 6000.00, 30),
('C', 12000.00, 70);

-- Денис: студент, оплатил сразу -> скидка 10%+5%=15%
-- Алина: член семьи (с Максимом), оплата не сразу -> скидка 15%
-- Максим: студент + член семьи -> скидка 15%+5%=20%
INSERT INTO bil6demo."Enrollments" ("StudentId", "InstructorId", "CourseId", "StartDate", "PaidUpfront", "Status", "DiscountPercent", "FinalPrice") VALUES
(1, 1, 1, '2026-04-01', true, 'Обучается', 15.00, 8075.00),
(2, 2, 1, '2026-04-05', false, 'Обучается', 15.00, 8075.00),
(3, 3, 2, '2026-05-01', false, 'Обучается', 20.00, 4800.00);

INSERT INTO bil6demo."PracticalLessons" ("EnrollmentId", "CarId", "Date", "DurationMinutes") VALUES
(1, 1, '2026-06-01 10:00:00', 60),
(2, 2, '2026-06-03 14:00:00', 90),
(3, 3, '2026-06-05 16:00:00', 60);

COMMIT;