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
 ├── app/
 │    ├── core/                # globale Services, Header-Component, Models
 │    ├── shared/              # wiederverwendbare UI-Komponenten, Pipes, Directives
 │    ├── features/
 │    │     ├── report/        # Feature-Modul für Mangelmeldung
 │    │     │     ├── report.component.ts
 │    │     │     ├── report-form/
 │    │     │     │     ├── report-form.component.ts
 │    │     │     │     ├── category-select.component.ts
 │    │     │     │     ├── description-field.component.ts
 │    │     │     │     ├── submit-button.component.ts
 │    │     │     └── report.service.ts
 |    |     └── photo/         # Photo-Features (Modul-Struktur wie report/)
 │    │     └── map/           # zukünftige Standort-/Kartenfeatures
 |    |
 │    └── app.module.ts
 ├── assets/
 └── environments/
```

***
# Backend
### Maven
### Springboot
### Database
