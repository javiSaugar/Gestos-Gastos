# Gestos-Gastos

Aplicación web para controlar gastos personales, con **API en ASP.NET Core** y **frontend en Vue 3**.

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_9-512BD4?logo=dotnet&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

> 🚧 **En desarrollo.** Ahora mismo contiene la base del proyecto (API + cliente conectados); las funcionalidades de gastos se irán añadiendo.

## Estructura

```
Gestos-Gastos.sln
├── Gestos-Gastos.Server/    API REST en ASP.NET Core (.NET 9)
└── gestos-gastos.client/    SPA en Vue 3 + Vite
```

## Ejecutarlo en local

Requisitos: [.NET SDK 9](https://dotnet.microsoft.com/download) y Node.js 20+.

**Con Visual Studio:** abre `Gestos-Gastos.sln` y ejecuta; arranca la API y el cliente a la vez.

**Desde terminal:**

```bash
cd gestos-gastos.client && npm install && cd ..
dotnet run --project Gestos-Gastos.Server
```

## Próximos pasos

- [ ] Modelo de gastos y categorías
- [ ] CRUD de gastos en la API
- [ ] Listado y resumen mensual en el cliente

## Autor

**Javier Saugar** · [LinkedIn](https://www.linkedin.com/in/javiersaugar12/) · [GitHub](https://github.com/javiSaugar)
