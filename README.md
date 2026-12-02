# AppForSEII2526 · Gestión de un concesionario de coches
 
Aplicación web para gestionar un concesionario: compra, alquiler, reseñas, reservas y mantenimientos de coches. Está hecha con **ASP.NET Core (.NET 8)**, **Entity Framework Core** y **Blazor**.
 
Es el proyecto en equipo de la asignatura **Ingeniería del Software II** (Grado en Ingeniería Informática, UCLM, curso 2025-26). Lo desarrollamos cuatro personas entre septiembre y diciembre de 2025, en sprints, con issues, ramas por tarea y pull requests. El repositorio original, con las issues y los pull requests, está en [ISII-2526-GrupoB-PorfaCompila/ISII2526PorfaCompila](https://github.com/ISII-2526-GrupoB-PorfaCompila/ISII2526PorfaCompila).
 
![.NET](https://img.shields.io/badge/.NET%208-512BD4?style=flat&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat&logo=blazor&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat)
![xUnit](https://img.shields.io/badge/xUnit-5C2D91?style=flat)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
 
<!-- Captura de la pantalla de alquiler aquí -->
 
## Arquitectura
 
```
src/
├── AppForSEII2526.API    → API REST (ASP.NET Core Web API, EF Core, Identity)
└── AppForSEII2526.Web    → Interfaz web (Blazor) que consume la API
test/
├── AppForSEII2526.UT     → Tests unitarios de los controladores (xUnit + Moq)
└── AppForSEII2526.UIT    → Tests de interfaz end-to-end (Selenium)
```
 
- **Datos:** Entity Framework Core con enfoque Code First y migraciones, sobre SQL Server. Los tests usan SQLite en memoria.
- **Autenticación:** ASP.NET Core Identity.
- **Integración continua:** GitHub Actions compila la solución y ejecuta los tests en cada push y en cada pull request.
## Mi parte: caso de uso «Alquilar coches»
 
Desarrollé este caso de uso completo, desde el modelo hasta las pruebas:
 
- **Modelo de datos:** las entidades `Car`, `Rental` y `RentalItem` con sus restricciones, el diagrama de clases y la migración.
- **API:** endpoints para seleccionar coches disponibles (GET), consultar el detalle de un alquiler (GET) y crearlo (POST), con sus DTO.
- **Tests unitarios** de los tres endpoints con xUnit y Moq.
- **Interfaz en Blazor:** las páginas de selección, detalle y creación del alquiler.
- **Tests de interfaz con Selenium** y documentación de los casos de prueba.
- **Script de base de datos de prueba** común para todo el equipo.
El resto de casos de uso (comprar, reseñar y mantenimiento de coches) los desarrollaron mis compañeros [Francisco Sánchez](https://github.com/PacoSanchez26), [Elías Lucas](https://github.com/Elias100cas) y [Carlos Camacho](https://github.com/CarlosJ2004).
 
## Cómo ejecutarlo
 
Requisitos: **.NET 8 SDK** y **SQL Server LocalDB** (se instala con Visual Studio).
 
```bash
git clone https://github.com/SteAngel02/AppForSEII2526.git
cd AppForSEII2526
 
# Crear la base de datos
dotnet ef database update --project src/AppForSEII2526.API
 
# Arrancar la API y la web (en dos terminales)
dotnet run --project src/AppForSEII2526.API
dotnet run --project src/AppForSEII2526.Web
```
 
En Visual Studio, también puedes abrir `AppForSEII2526.sln` y configurar la API y la web como proyectos de inicio múltiples.
 
Para ejecutar los tests unitarios:
 
```bash
dotnet test test/AppForSEII2526.UT
```
 
## Licencia
 
GPL-3.0
