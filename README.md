# ORG-FINANCIAL-SYSTEM

A web-based system for managing an organization's financial records, with reports, user accounts and activity logs.

## Modules
- Dashboard (Read)
- Information Management (Create, Read, Update, Delete)
- Reports (Read)
- User Management (Create, Read, Update, Delete)
- Activity Logs

## Requirements
- PHP 8.2.12
- Composer
- Node.js and npm
- MySQL 

## Setup
1. Clone the repo:
   git clone <repo-url>
2. Go into the folder:
   cd ORG-FINANCIAL-SYSTEM
3. Install dependencies:
   composer install
   npm install
4. Copy the environment file:
   cp .env.example .env
5. Generate the app key:
   php artisan key:generate
6. Create an empty database, then put its name and login in .env
   (DB_DATABASE, DB_USERNAME, DB_PASSWORD)
7. Run the migrations:
   php artisan migrate
8. Start the app:
   php artisan serve

## Git Rules
- Never commit .env or real passwords.
- main must always work. Do not push to it directly.
- Make one branch per person: feature/<name>-<task>
- Pull the latest main before you start work.
- Merge into main through a pull request.

## Team
| Role | Member |
|------|--------|
| Backend | Allan Ray P. Borlagdan|
| Frontend | Jamesbryant Gerona|
| Database Admin | Mark Daniel O. Venenoso |
| System Support | Justin P. Torres |
| Documentation | Renier Bolivar|
