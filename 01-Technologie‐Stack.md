# Frontend
siehe [hier](https://github.com/AlexandraIllner/wps_radvis/blob/main/frontend/package-lock.json)
#### Angular 
20.3.6
#### Angular-Material 
20.2.9
#### Dotenv
zum Speichern geheimer Umgebungsvariablen, siehe [hier](https://www.npmjs.com/package/dotenv)

## Vorschlag Projektstruktur
orientiert sich an [Angular Essentials](https://angular.dev/essentials/components):
> Components are the main building blocks of Angular applications. Each component represents a part of a larger web page. Organizing an application into components helps provide structure to your project, clearly separating code into specific parts that are easy to maintain and grow over time.

und [Best Practices](https://www.devacetech.com/insights/angular-project-structure-best-practices)

```
src/
 └── app/
      ├── app.config.ts       # bootstrap configuration (Router, Providers, etc.)
      ├── app.component.ts    # root standalone component
      ├── core/               # globale Services, Layout, Guards
      │    ├── header.component.ts
      │    └── api.service.ts
      ├── features/
      │    ├── report/
      │    │     ├── report.component.ts
      │    │     ├── report.routes.ts
      │    │     └── report.service.ts
      │    ├── map/
      │    │     ├── map.component.ts
      │    │     ├── map.routes.ts
      │    │     └── map.service.ts
      |    └── photo/         # Photo-Features (Modul-Struktur wie report/, map/)     
      |      
      ├── shared/             # optionale Wiederverwendungs-Komponenten, Pipes, Directives
      │    ├── button.component.ts
      │    └── form-field.directive.ts
      └── main.ts
```

***
# Backend
### Maven
### Springboot
### Database
