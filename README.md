<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:00e5ff&height=170&section=header&text=StayBill&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Sistema%20de%20facturaci%C3%B3n%20hotelera&descAlignY=60&descSize=18" width="100%" alt="StayBill" />

![Java](https://img.shields.io/badge/Java_21-0d1117?style=for-the-badge&logo=openjdk&logoColor=00e5ff)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0d1117?style=for-the-badge&logo=springboot&logoColor=00e5ff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=00e5ff)
![React](https://img.shields.io/badge/React_19-0d1117?style=for-the-badge&logo=react&logoColor=00e5ff)
![Tailwind](https://img.shields.io/badge/Tailwind_4-0d1117?style=for-the-badge&logo=tailwindcss&logoColor=00e5ff)
![Estado](https://img.shields.io/badge/estado-en_desarrollo-7c4dff?style=for-the-badge)

</div>

Aplicación cliente-servidor para gestionar folios, huéspedes y la facturación de un hotel.
Proyecto universitario: API REST en **Spring Boot** + frontend en **React**.

![Panel de control](docs/capturas/panel.png)

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Security (BCrypt), Spring Data JPA, PostgreSQL |
| Frontend | React 19, Vite, React Router, Tailwind CSS 4, Axios |
| Diseño | Google Stitch |

## Capturas

### Inicio de sesión
![Login](docs/capturas/login.png)

### Registro
![Registro](docs/capturas/registro.png)

### Panel de control
![Panel](docs/capturas/panel.png)

### Facturación y comprobantes
![Facturación](docs/capturas/facturacion.png)

### Detalle de factura
![Detalle de factura](docs/capturas/detalle-factura.png)

### Huéspedes y cuentas
![Huéspedes](docs/capturas/huespedes.png)

## Estructura

```
staybill/
├── staybill/               # Backend (Spring Boot)
├── frontend-app-ing-web/   # Frontend (React + Vite)
├── docs/capturas/          # Capturas del README
├── PLAN_DE_TRABAJO.md      # Plan por fases
└── ESTADO_DEL_PROYECTO.md  # Avance del proyecto
```

## Cómo ejecutarlo

### 1. Base de datos
Crear una base PostgreSQL llamada `staybill`. Las credenciales se leen de variables de entorno
(`DB_URL`, `DB_USER`, `DB_PASSWORD`); si no las defines, usa los valores por defecto de
`staybill/src/main/resources/application.properties`.

### 2. Backend (puerto 8080)
```bash
cd staybill
./mvnw spring-boot:run
```

### 3. Frontend (puerto 5173)
```bash
cd frontend-app-ing-web
cp .env.example .env
bun install      # o: npm install
bun run dev      # o: npm run dev
```

Abrir http://localhost:5173

## Endpoints disponibles

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/auth/registro` | Crea un usuario (contraseña encriptada con BCrypt). 409 si el correo ya existe |
| POST | `/api/auth/login` | Inicia sesión. 401 credenciales incorrectas, 403 cuenta inactiva |

## Estado

El avance por fases está en [ESTADO_DEL_PROYECTO.md](ESTADO_DEL_PROYECTO.md).

## Autor

**Jeanderli Mendoza** — [@Jeanderli](https://github.com/Jeanderli)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00e5ff,100:0d1117&height=90&section=footer" width="100%" alt="" />
