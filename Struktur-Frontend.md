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