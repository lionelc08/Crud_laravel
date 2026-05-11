# CRUD Rápido con Laravel

Proyecto desarrollado en **Laravel** para la creación rápida de un sistema CRUD utilizando el paquete `ibex/crud-generator`.

---

## 🛠 Tecnologías Utilizadas

- PHP 8.5
- Laravel 13
- Composer
- SQLite
- Bootstrap
- Laravel UI
- Ibex CRUD Generator

---

# ⚙ Requisitos

Antes de ejecutar el proyecto asegúrate de tener instalado:

- PHP 8.5 o superior
- Composer
- Node.js y npm
- Laravel Installer
- WampServer / XAMPP / Laragon

---

# 🚀 Instalación del Proyecto

## 1. Crear el proyecto Laravel

```powershell
laravel new crud_rapido
```

Entrar a la carpeta del proyecto:

```powershell
cd crud_rapido
```

---

## 2. Instalar el generador CRUD

```powershell
composer require ibex/crud-generator --dev
```

Publicar la configuración:

```powershell
php artisan vendor:publish --tag=crud
```

---

## 3. Crear el modelo y migración

```powershell
php artisan make:model Product -m
```

Ejecutar migraciones:

```powershell
php artisan migrate
```

---

## 4. Generar el CRUD

```powershell
php artisan make:crud products
```

Seleccionar:

```text
bootstrap
```

---

## 5. Agregar ruta

Abrir el archivo:

```text
routes/web.php
```

Agregar:

```php
Route::resource('products', ProductController::class);
```

---

## 6. Ejecutar servidor

```powershell
php artisan serve
```

Servidor disponible en:

```text
http://127.0.0.1:8000
```

---

# 📂 Estructura Generada

El CRUD genera automáticamente:

- Modelo
- Controlador
- Vistas Blade
- Formularios
- Layouts
- Requests
- Rutas CRUD

---

# 🗄 Base de Datos

El proyecto utiliza SQLite por defecto.

Laravel crea automáticamente:

```text
database/database.sqlite
```

Migraciones ejecutadas:

- users
- cache
- jobs
- products

---

# ⚠ Problemas Encontrados

Durante la instalación apareció el error relacionado con Xdebug:

```text
Failed loading php_xdebug
```

Esto ocurre porque la DLL de Xdebug no coincide con la versión instalada de PHP.

Sin embargo, el proyecto funciona correctamente.

---

# 📦 Dependencias Instaladas

Principales paquetes utilizados:

- laravel/framework
- laravel/ui
- ibex/crud-generator
- laravel/tinker
- phpunit/phpunit

---

# 🎨 Interfaz

Se utilizó:

- Blade
- Bootstrap

El sistema permite:

- Crear productos
- Editar productos
- Eliminar productos
- Visualizar productos

---

# ▶ Compilar Recursos Frontend

Después de instalar Laravel UI ejecutar:

```powershell
npm install
npm run dev
```

---

# 📌 Comandos Utilizados

```powershell
laravel new crud_rapido

cd crud_rapido

composer require ibex/crud-generator --dev

php artisan vendor:publish --tag=crud

php artisan make:model Product -m

php artisan migrate

php artisan make:crud products

php artisan serve
```

---

# 👨‍💻 Autor

## Lionel Córdoba

Proyecto académico desarrollado utilizando Laravel y generación automática de CRUD.
