# Sistema de Historias Clínicas

## Descripción
Sistema de gestión de historias clínicas para una clínica médica. Permite registrar pacientes, médicos por especialidad, citas médicas e historias clínicas con diagnósticos y medicamentos.

## Tecnologías
- **Base de datos:** PostgreSQL
- **BaaS:** Supabase

---

## Tablas

| Tabla | Descripción |
|---|---|
| `specializations` | Especialidades médicas disponibles |
| `patients` | Pacientes registrados en la clínica |
| `doctors` | Médicos con su especialidad |
| `appointments` | Citas médicas agendadas |
| `medical_records` | Historias clínicas de cada paciente |

---

## Relaciones

- Una **especialidad** puede tener muchos **médicos** (1:N)
- Un **paciente** puede tener muchas **citas** (1:N)
- Un **médico** puede tener muchas **citas** (1:N)
- Un **paciente** puede tener muchos **registros médicos** (1:N)
- Una **especialidad** puede tener muchas **citas** (1:N)

---

## Modelo Físico PostgreSQL

```sql

CREATE TABLE specializations (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  status BOOLEAN DEFAULT true,
  created TIMESTAMP DEFAULT NOW(),
  modified TIMESTAMP DEFAULT NOW(),
  created_id INTEGER,
  modified_id INTEGER
);

CREATE TABLE patients (
  id SERIAL PRIMARY KEY,
  names VARCHAR(100),
  surnames VARCHAR(100),
  dni VARCHAR(8),
  phone VARCHAR(9),
  date_brithday DATE,
  status BOOLEAN DEFAULT true,
  created TIMESTAMP DEFAULT NOW(),
  modified TIMESTAMP DEFAULT NOW(),
  created_id INTEGER,
  modified_id INTEGER
);

CREATE TABLE doctors(
  id SERIAL PRIMARY KEY,
  names VARCHAR(100),
  surnames VARCHAR(100),
  dni VARCHAR(8),
  phone VARCHAR(9),
  specialization_id INTEGER REFERENCES specializations(id),
  status BOOLEAN DEFAULT true,
  created TIMESTAMP DEFAULT NOW(),
  modified TIMESTAMP DEFAULT NOW(),
  created_id INTEGER,
  modified_id INTEGER
);


CREATE TABLE medical_records(
  id SERIAL PRIMARY KEY,
  patient_id INTEGER REFERENCES patients(id),
  doctor_id INTEGER REFERENCES doctors(id),
  visit_date DATE,
  diagnosis VARCHAR(200),
  disease VARCHAR(200),
  medication VARCHAR(200),
  status BOOLEAN DEFAULT true,
  created TIMESTAMP DEFAULT NOW(),
  modified TIMESTAMP DEFAULT NOW(),
  created_id INTEGER,
  modified_id INTEGER
);

CREATE TABLE appointments(
  id SERIAL PRIMARY KEY,
  patient_id INTEGER REFERENCES patients(id),
  doctor_id INTEGER REFERENCES doctors(id),
  specialization_id INTEGER REFERENCES specializationS(id),
  appointment_date DATE,
  state VARCHAR(20),
  status BOOLEAN DEFAULT true,
  created TIMESTAMP DEFAULT NOW(),
  modified TIMESTAMP DEFAULT NOW(),
  created_id INTEGER,
  modified_id INTEGER
);
```

---

## Implementación en Supabase

1. Crear proyecto en [supabase.com](https://supabase.com)
2. Ir a **SQL Editor**
3. Pegar el SQL en el orden correcto
4. Ejecutar con **Run**
5. Verificar tablas en **Table Editor**

---

## Autor
Laboratorio de Desarrollo de Aplicaciones Web  
Docente: Mc. Carlo Corrales D.