# Этап 5. Реализация — решение кейса «Библиотека»

## 1. SQL-скрипт создания БД (DDL)

```sql
    ON doctor (specialization);
-Услуги по специализации
CREATE INDEX idx_service_specialization
    ON service (specialization);
-Поиск пациента по фамилии без учёта регистра
CREATE INDEX idx_patient_last_name_lower
    ON patient (LOWER(last_name));
-Обратный поиск телефонов и полисов пациента
CREATE INDEX idx_phone_patient
    ON phone (patient_card);
CREATE INDEX idx_policy_patient
    ON policy (patient_card);
-Свободные слоты по времени
CREATE INDEX idx_slot_free_time
    ON schedule_slot (start_time)
    WHERE status = 'свободен';
-Записи пациента
CREATE INDEX idx_appointment_patient
    ON appointment (patient_card);
-Отчёты по услуге, статусу и дате создания
CREATE INDEX idx_appointment_service_status_created
    ON appointment (service_code, status, created_at);
-Визиты врача и визиты за период
CREATE INDEX idx_visit_doctor
    ON visit (doctor_number);
CREATE INDEX idx_visit_time
    ON visit (visit_time);
```

## 2. SQL-скрипт начальных данных (INSERT)

Данные покрывают все типовые сценарии: NULL-значения, все значения перечислений, граничные случаи (максимальные/минимальные значения), дублирование логики для проверки ограничений.

```sql
INSERT INTO schedule_slot (doctor_number, start_time, duration_min, status, unavailability_reason) VALUES
('D-001', TIMESTAMP '2026-12-15 09:00:00', 30, 'забронирован', NULL),
('D-001', TIMESTAMP '2026-12-15 09:30:00', 30, 'свободен', NULL),
('D-002', TIMESTAMP '2026-12-15 10:00:00', 40, 'забронирован', NULL),
('D-003', TIMESTAMP '2026-12-15 11:00:00', 30, 'свободен', NULL),
('D-002', TIMESTAMP '2026-12-15 11:00:00', 40, 'недоступен', 'Плановое совещание');
INSERT INTO appointment (patient_card, slot_id, service_code, status, created_at, cancellation_reason) VALUES
('P-0001',
 (SELECT slot_id FROM schedule_slot WHERE doctor_number='D-001' AND start_time=TIMESTAMP '2026-12-15 09:00:00'),
 'S-001', 'проведена', TIMESTAMP '2026-12-10 12:15:00', NULL),
('P-0002',
 (SELECT slot_id FROM schedule_slot WHERE doctor_number='D-002' AND start_time=TIMESTAMP '2026-12-15 10:00:00'),
 'S-003', 'подтверждена', TIMESTAMP '2026-12-11 14:30:00', NULL);
INSERT INTO visit (appointment_id, doctor_number, visit_time, icd_diagnosis, complaints, recommendations, status) VALUES
((SELECT appointment_id FROM appointment WHERE patient_card='P-0001' AND service_code='S-001'),
 'D-001', TIMESTAMP '2026-12-15 09:00:00', 'J00',
 'Повышенная температура, насморк',
 'Покой, обильное питьё, контроль температуры', 'состоялся');
COMMIT;
-Проверка количества строк в каждой таблице
SELECT 'specialization' AS table_name, COUNT(*) AS row_count FROM specialization
UNION ALL SELECT 'branch', COUNT(*) FROM branch
UNION ALL SELECT 'doctor', COUNT(*) FROM doctor
UNION ALL SELECT 'service', COUNT(*) FROM service
UNION ALL SELECT 'patient', COUNT(*) FROM patient
UNION ALL SELECT 'phone', COUNT(*) FROM phone
UNION ALL SELECT 'policy', COUNT(*) FROM policy
UNION ALL SELECT 'schedule_slot', COUNT(*) FROM schedule_slot
UNION ALL SELECT 'appointment', COUNT(*) FROM appointment
UNION ALL SELECT 'visit', COUNT(*) FROM visit
UNION ALL SELECT 'employee', COUNT(*) FROM employee
ORDER BY table_name;
```

## 3. Каталог запросов (решение задач из ТЗ)

### Задача №1. Поиск свободных слотов для записи к врачу

```sql
SELECT
    s.slot_id AS "Номер слота",
    s.start_time AS "Дата и время",
    d.last_name || ' ' || d.first_name AS "Врач",
    sp.name AS "Специальность",
    b.name AS "Филиал",
    s.duration_min AS "Длительность (мин)"
FROM schedule_slot s
JOIN doctor d
    ON s.doctor_number = d.personnel_number
JOIN specialization sp
    ON d.specialization = sp.name
JOIN branch b
    ON d.branch_code = b.branch_code
WHERE s.status = 'свободен'
ORDER BY s.start_time;
```

![](photos/task-01.png)

### Задача №2. Просмотр записей пациентов с информацией о враче и услуге

```sql
SELECT
    a.appointment_id AS "Номер записи",
    p.last_name || ' ' || p.first_name AS "Пациент",
    d.last_name || ' ' || d.first_name AS "Врач",
    sv.name AS "Услуга",
    a.status AS "Статус записи",
    ss.start_time AS "Дата и время приёма"
FROM appointment a
JOIN patient p
    ON a.patient_card = p.card_number
JOIN schedule_slot ss
    ON a.slot_id = ss.slot_id
JOIN doctor d
    ON ss.doctor_number = d.personnel_number
JOIN service sv
    ON a.service_code = sv.service_code
ORDER BY ss.start_time;
```

![](photos/task-02.png)

### Задача №3. Отчёт о количестве записей по врачам

```sql
SELECT
    d.personnel_number AS "Табельный номер",
    d.last_name || ' ' || d.first_name AS "Врач",
    sp.name AS "Специальность",
    COUNT(a.appointment_id) AS "Количество записей"
FROM doctor d
JOIN specialization sp
    ON d.specialization = sp.name
LEFT JOIN schedule_slot ss
    ON d.personnel_number = ss.doctor_number
LEFT JOIN appointment a
    ON ss.slot_id = a.slot_id
GROUP BY
    d.personnel_number,
    d.last_name,
    d.first_name,
    sp.name
ORDER BY "Количество записей" DESC;
```

![](photos/task-03.png)

---

## 4. Описание проверок ограничений

| № | Проверка | Ожидаемый результат |
| --- | --- | --- |
| 1 | Добавление пациента с уже существующим card_number. | Нарушение PRIMARY KEY. |
| 2 | Добавление записи со ссылкой на несуществующего пациента P-9999. | Нарушение FOREIGN KEY. |
| 3 | Добавление повторяющегося номера телефона. | Нарушение PRIMARY KEY таблицы phone. |
| 4 | Добавление слота с duration_min = 0. | Нарушение CHECK (duration_min > 0). |
| 5 | Добавление записи с недопустимым статусом. | Нарушение CHECK допустимых статусов appointment. |
| 6 | Добавление второй записи для уже используемого slot_id. | Нарушение UNIQUE (slot_id) таблицы appointment. |

### Примеры ошибок при нарушении ограничений (скрин из БД)

**1. Нарушение PK (повтор карты пациента)**

```sql
ERROR: duplicate key value violates
unique constraint "patient_pkey"
DETAIL: Key (card_number)=(P-0001)
already exists.
```

**2. Нарушение FK (несуществующий пациент)**

```sql
ERROR: insert or update on table
"appointment" violates foreign key constraint
```

**3. Нарушение UNIQUE (уникальность телефона)**

```sql
ERROR: duplicate key value violates
unique constraint "phone_pkey"
```

**4. Нарушение CHECK (длительность приёма)**

```sql
ERROR: new row for relation "schedule_slot" violates check constraint "schedule_slot_duration_min_check"
Detail: Failing row contains (7, D-001, 2026-12-16 09:00:00, 0, свободен, null).
```

## 5. Соответствие требованиям и бизнес-правилам

В таблице сопоставлены правила предметной области с фактически реализованными средствами базы данных. Правила, требующие логики приложения или триггеров, не обозначаются как реализованные на уровне текущей схемы.

| Бизнес-правило | Реализация в базе данных |
| --- | --- |
| Запись ссылается на существующего пациента. | FOREIGN KEY appointment.patient_card → patient.card_number. |
| Запись ссылается на существующую услугу. | FOREIGN KEY appointment.service_code → service.service_code. |
| Запись ссылается на существующий временной слот. | FOREIGN KEY appointment.slot_id → schedule_slot.slot_id. |
| Один слот не используется более чем одной записью. | UNIQUE(slot_id) в appointment; действует для всех записей, не только активных. |
| У врача не должно быть двух слотов с одинаковым временем начала. | UNIQUE(doctor_number, start_time) в schedule_slot; пересечение интервалов не проверяется. |
| Статус записи должен быть допустимым. | CHECK appointment_status_check. |
| У отменённой записи должна быть причина. | CHECK chk_cancellation_reason. |
| Продолжительность слота должна быть положительной. | CHECK (duration_min > 0). |
| Стоимость услуги не может быть отрицательной. | CHECK (base_price >= 0). |
| Дата окончания полиса не раньше даты начала. | CHECK chk_policy_dates. |
| Тип пациента и полиса выбирается из заданного перечня. | CHECK patient_patient_type_check и policy_type_check. |
| Пациента нельзя удалить, если на него ссылается запись. | ON DELETE RESTRICT для appointment.patient_card. |
