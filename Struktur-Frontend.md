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
 │    │     └── map/           # zukünftige Standort-/Kartenfeatures
 │    └── app.module.ts
 ├── assets/
 └── environments/
```