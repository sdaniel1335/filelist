# AGENTS.md

- All PHP code must remain compatible with PHP 5.3 through PHP 8.x. Do not use syntax, language features, or APIs that are unavailable in PHP 5.3 or incompatible with PHP 8.x.
- Use `snake_case` for variables, functions, methods, and properties, and `PascalCase` for classes.
- Use 2 spaces for indentation. Do not use tabs.
- Keep the project version at `0.1.0` for now. Do not increment or otherwise change it unless the user explicitly requests a version change.
- The `.deploy.ini` file contains deployment, web, FTP, SSH, and MySQL configuration. Never modify, delete, commit, or expose this file or its contents.
- Keep everything as simple as possible. Avoid unnecessary complexity, abstraction, and overengineering.
- This project is built on `sdaniel1335/vcframework`, which is included in this repository.
- Treat the included VC Framework files as read-only. Never modify, replace, or duplicate them.
- Implement all changes within the application using the existing functionality and conventions of VC Framework.
- Never modify `v/_app/topbar.php`.
- Always preserve the `MODULE` file. Never modify, rename, or delete it.
- Do not introduce new dependencies, libraries, frameworks, or architectural components.
- Do not use Composer or introduce Composer-related files or dependencies.
- Keep application code in the `v` and `c` directories whenever possible. Avoid introducing separate helpers, libraries, services, or additional architectural layers.
- Make only the changes necessary to fulfill the user's request. Avoid unrelated refactoring, formatting changes, and modifications.
- Update `install.sql` directly for database schema changes. Do not create separate migration, merge, or upgrade SQL files.
- Follow the existing project structure, coding style, and conventions.
