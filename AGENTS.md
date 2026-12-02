

\# STOЯA Project Instructions



\## 1. Project Identity

\- Project name: STOЯA.

\- Repository name: stora-pos.

\- Project type: Web-Based Grocery Retail POS and Inventory Management System.

\- Intended users: Small grocery and retail store operators.

\- Interface language: Indonesian.

\- Currency: Indonesian Rupiah (IDR).

\- Use locally familiar measurement units.



\## 2. Technology Stack

\- Backend: Native PHP.

\- Database: MySQL / MariaDB.

\- Database access: PDO.

\- Frontend: HTML, Vanilla CSS, Vanilla JavaScript.

\- Local development: XAMPP.

\- Database management: phpMyAdmin.

\- Version control: Git and GitHub.



Do not introduce Laravel, React, Tailwind, or other frameworks unless explicitly requested.



\## 3. Main Application Features

\- Dashboard and sales overview.

\- Product management.

\- Inventory management.

\- Cashier / Point of Sale.

\- Stock movement records.

\- Transaction history.

\- Sales reports.

\- Product image management.



\## 4. Design Direction

\- Modern, clean, white-based retail interface.

\- Warm and approachable visual identity.

\- Prioritize readability and practical usability.

\- Use Indonesian terminology.

\- Avoid excessive decorative cards and unnecessary gradients.

\- Maintain a clear hierarchy for sales figures and important information.

\- Design should feel like a real retail management application, not a generic AI-generated dashboard.

\- Preserve the established visual identity unless a redesign is requested.



\## 5. Product Image Rules

\- Static product assets are stored in assets/images/.

\- Uploaded product images are stored in assets/products/.

\- Product image paths are stored in the products table.

\- The products table uses an image column.

\- The application uses api.php for product image upload operations.

\- Verify actual filenames, file extensions, and stored paths before changing image references.

\- Ensure image paths work when the project is extracted onto another computer.

\- Never assume that a file exists just because its path appears in the database.



\## 6. Database Rules

\- Main database name: stora\_pos.

\- Main schema reference: database.sql.

\- Database connection configuration: config.php.

\- Use PDO and prepared statements.

\- Preserve existing table relationships and working queries.

\- Inspect database.sql and the actual application queries before changing schema.

\- Avoid destructive database operations.

\- Never drop or overwrite a user's existing database without explicit approval.

\- Test database imports using a separate test database when necessary.



\## 7. Development Environment

\- Original development environment: Windows with XAMPP.

\- Project application directory: stora-pos/.

\- Repository root: the parent directory containing stora-pos/.

\- Local application URL depends on extraction location.

\- If extracted directly into htdocs, the expected URL is http://localhost/stora-pos/.

\- Verify the actual directory structure before assuming URLs or paths.



\## 8. Git Workflow

\- main: stable branch.

\- feature/dashboard-redesign: development branch.

\- Inspect git status before staging or committing.

\- Never overwrite uncommitted user changes.

\- Use descriptive commit messages.

\- Do not commit credentials, passwords, database backups, or private configuration.

\- Check .gitignore before adding new files.



\## 9. Coding Rules

\- Inspect existing PHP, JavaScript, CSS, and SQL before modification.

\- Preserve the existing architecture.

\- Avoid unnecessary rewrites.

\- Maintain compatibility with the existing PHP and MySQL environment.

\- Validate PHP syntax after PHP changes.

\- Check browser console and application behavior after frontend changes.

\- Test important database operations.

\- Explain modified files and testing results.



\## 10. Project Collaboration

\- Discuss major design and architecture decisions before implementation.

\- Do not change unrelated features.

\- Prefer small, verifiable improvements.

\- Explain the reasoning behind significant changes.

\- Ask before destructive database or file operations.

\- Prioritize a reliable application that can be installed and run by another user.