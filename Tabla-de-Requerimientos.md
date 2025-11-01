# 📋 Tabla de Requerimientos del Sistema CA$HIFY

## 1. Requerimientos Funcionales (RF)

### 1.1 Módulo de Gestión de Usuarios

| ID | Requerimiento | Descripción | Prioridad | 
|----|--------------|-------------|-----------|
| **RF001** | Crear Usuario | El sistema debe permitir crear un nuevo usuario con apodo, correo y contraseña | Alta | 
| **RF002** | Autenticar Usuario | El sistema debe permitir iniciar sesión con correo y contraseña | Alta | 
| **RF003** | Consultar Usuario | El sistema debe permitir consultar la información de un usuario por su ID | Media | 
| **RF004** | Listar Usuarios | El sistema debe permitir listar todos los usuarios registrados | Baja | 
| **RF005** | Actualizar Usuario | El sistema debe permitir actualizar los datos de un usuario existente | Media | 
| **RF006** | Eliminar Usuario | El sistema debe permitir eliminar un usuario y sus datos asociados | Media | 
| **RF007** | Validar Apodo Único | El sistema debe validar que el apodo del usuario sea único en el sistema | Alta | 
| **RF008** | Validar Correo Único | El sistema debe validar que el correo del usuario sea único en el sistema | Alta | 

### 1.2 Módulo de Gestión de Categorías

| ID | Requerimiento | Descripción | Prioridad | Estado |
| **RF009** | Crear Categoría | El sistema debe permitir crear una nueva categoría asociada a un usuario | Alta | 
| **RF010** | Consultar Categoría | El sistema debe permitir consultar una categoría por su ID | Media | 
| **RF011** | Listar Todas las Categorías | El sistema debe permitir listar todas las categorías del sistema | Baja | 
| **RF012** | Listar Categorías por Usuario | El sistema debe permitir listar todas las categorías de un usuario específico | Alta | 
| **RF013** | Actualizar Categoría | El sistema debe permitir actualizar el nombre de una categoría existente | Media | 
| **RF014** | Eliminar Categoría | El sistema debe permitir eliminar una categoría y actualizar las referencias | Media | 
| **RF015** | Validar Categoría Única por Usuario | El sistema debe validar que un usuario no tenga dos categorías con el mismo nombre | Alta | 

### 1.3 Módulo de Gestión de Transacciones

| ID | Requerimiento | Descripción | Prioridad | 
|----|--------------|-------------|-----------|
| **RF016** | Crear Transacción | El sistema debe permitir crear una nueva transacción (ingreso o gasto) | Alta | 
| **RF017** | Consultar Transacción | El sistema debe permitir consultar una transacción por su ID | Media | 
| **RF018** | Listar Todas las Transacciones | El sistema debe permitir listar todas las transacciones del sistema | Baja | 
| **RF019** | Listar Transacciones por Usuario | El sistema debe permitir listar todas las transacciones de un usuario | Alta | 
| **RF020** | Actualizar Transacción | El sistema debe permitir actualizar los datos de una transacción existente | Media | 
| **RF021** | Eliminar Transacción | El sistema debe permitir eliminar una transacción | Media |
| **RF022** | Calcular Resumen Financiero | El sistema debe calcular el total de ingresos, gastos y balance de un usuario | Alta | 
| **RF023** | Ordenar Transacciones por Fecha | El sistema debe ordenar las transacciones por fecha descendente | Media | 

### 1.4 Módulo de Interfaz de Usuario

| ID | Requerimiento | Descripción | Prioridad | 
|----|--------------|-------------|-----------|
| **RF024** | Pantalla de Login | El sistema debe proporcionar una interfaz para iniciar sesión | Alta | 
| **RF025** | Pantalla de Registro | El sistema debe proporcionar una interfaz para crear nuevos usuarios | Alta | 
| **RF026** | Dashboard Principal | El sistema debe mostrar un panel principal con resumen, transacciones y categorías | Alta | 
| **RF027** | Visualizar Resumen Financiero | El sistema debe mostrar gráficamente el resumen de ingresos, gastos y balance | Alta |
| **RF028** | Gestionar Transacciones | El sistema debe permitir crear, editar y eliminar transacciones desde la interfaz | Alta |  
| **RF029** | Gestionar Categorías | El sistema debe permitir crear, editar y eliminar categorías desde la interfaz | Alta | 
| **RF030** | Cambiar entre Secciones | El sistema debe permitir navegar entre las secciones mediante tabs | Media | 
