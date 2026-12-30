# 🥚 Lab 00 | Preparando nuestro laboratorio en Power Platform

[🏠 Volver a The Butterfly Agent Lab](../../README.md)

> Toda transformación comienza con un pequeño paso.

## 📋 Ficha del laboratorio

| Característica | Detalle |
| --- | --- |
| Etapa | 🥚 Egg |
| Nivel | 🟢 Principiante |
| Duración estimada | Pendiente de validación |
| Coste | Pendiente de evaluación |
| Estado | 🚧 En desarrollo |
| Laboratorio anterior | Ninguno |
| Siguiente laboratorio | Lab 01 · Instalación de Copilot Agent Kit |

## 🎯 Objetivo

Antes de empezar a construir, evaluar y mejorar nuestros agentes,
necesitamos preparar el entorno en el que vamos a trabajar.

En este primer laboratorio aprenderemos a identificar los recursos,
licencias, permisos y configuraciones necesarios para comenzar
nuestra aventura con Copilot Agent Kit.

También exploraremos las alternativas disponibles para aprender
y experimentar teniendo en cuenta los posibles costes asociados.

## 🎓 ¿Qué aprenderás?

Al finalizar este laboratorio serás capaz de:

- Identificar los requisitos técnicos de Copilot Agent Kit.
- Comprender qué licencias y permisos necesitas.
- Diferenciar los tipos de entornos de Power Platform.
- Preparar un entorno independiente de desarrollo.
- Configurar Microsoft Dataverse.
- Identificar posibles consumos y costes.
- Validar que el entorno está preparado para el siguiente laboratorio.

> [!IMPORTANT]
> Este laboratorio está en desarrollo. Su contenido se irá
> actualizando conforme se realicen y validen las pruebas.

## 📋 Requisitos previos

Antes de empezar a desplegar nuestras alas, vamos a comprobar
que tenemos todo lo necesario para preparar nuestro laboratorio.

### Requisitos obligatorios

| Requisito | Finalidad |
| --- | --- |
| Power Platform | Disponer de un entorno de trabajo |
| Microsoft Dataverse | Almacenar configuraciones y resultados |
| System Administrator | Instalar y configurar las soluciones |
| Power Apps | Ejecutar aplicaciones basadas en modelos |
| Power Automate | Ejecutar flujos con conectores Premium |
| Power Apps Component Framework | Utilizar componentes de código |
| Creator Kit | Proporcionar componentes avanzados de interfaz |
| Code Apps | Permitir aplicaciones desarrolladas con código |
| Políticas DLP compatibles | Permitir los conectores requeridos |

### Requisitos adicionales según funcionalidad

| Recurso | Finalidad |
| --- | --- |
| AI Builder o Copilot Credits | Ejecutar funcionalidades basadas en IA |
| Azure Application Insights | Obtener telemetría adicional |

> [!WARNING]
> Aunque Copilot Agent Kit es una solución de código abierto,
> su utilización puede requerir licencias de pago y consumir
> recursos adicionales.
> [!TIP]
> Recomendamos utilizar un entorno independiente para realizar
> las pruebas y minimizar el impacto sobre otros proyectos.

### 📚 Documentación oficial

- [Requisitos de Copilot Agent Kit](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/blob/main/PREREQUISITES.md)
- [Instalación de Creator Kit](https://learn.microsoft.com/power-platform/guidance/creator-kit/setup)
- [Power Apps Component Framework](https://learn.microsoft.com/power-apps/developer/component-framework/component-framework-for-canvas-apps)

Última revisión de requisitos: 29 de diciembre de 2026.

## 🔍 Paso 1. Comprobar la capacidad de Dataverse

Antes de crear nuestro entorno, debemos comprobar que disponemos
de suficiente capacidad de almacenamiento.

1. Accede al [Centro de administración de Power Platform](https://admin.powerplatform.microsoft.com/).
2. Selecciona Licencias.
3. Accede a Dataverse.
4. Abre la pestaña Resumen.
5. Comprueba la utilización por tipo de almacenamiento.

![Ejemplo de capacidad de almacenamiento de Dataverse](images/01-dataverse-capacity.png)

Para crear un entorno de espacio aislado (Sandbox), necesitamos
disponer de al menos 1 GB de capacidad de base de datos libre.

> [!IMPORTANT]
> La capacidad de almacenamiento, las licencias de usuario y los
> créditos de inteligencia artificial son recursos diferentes.
> Disponer de uno de ellos no garantiza disponer de los demás.

### Referencias

- [Creación de entornos en Power Platform](https://learn.microsoft.com/power-platform/admin/create-environment)

## 🔍 Paso 2. Comprobar la capacidad de Copilot Studio

Antes de realizar pruebas con agentes, es importante conocer
la capacidad disponible y cómo se distribuye entre los entornos.

1. Accede al Centro de administración de Power Platform.
2. Selecciona Licencias.
3. Accede a Copilot Studio.
4. Consulta el resumen de capacidad.
5. Selecciona la pestaña Entornos.

### Conceptos que debemos conocer

| Concepto | Descripción |
| --- | --- |
| Copilot Credits | Unidades de consumo de Copilot Studio |
| Capacidad de prepago | Créditos adquiridos previamente |
| Capacidad asignada | Créditos reservados para un entorno |
| Capacidad compartida | Créditos disponibles en el tenant |
| Pago por uso | Consumo facturado mediante Azure |

> [!TIP]
> Configurar alertas y controlar la distribución de créditos
> permite realizar pruebas con mayor control sobre el consumo.

<!-- Separación entre alertas -->

> [!WARNING]
> Disponer de Copilot Credits no implica tener cubiertas
> todas las licencias necesarias para ejecutar Copilot Agent Kit.

### Documentación sobre capacidad

- [Administración de Copilot Credits](https://learn.microsoft.com/power-platform/admin/manage-copilot-studio-copilot-credits-capacity)

## 🔐 Paso 3. Comprobar las licencias y capacidades de IA

Antes de instalar Copilot Agent Kit, debemos verificar los
derechos de uso asociados a nuestra cuenta.

### Power Apps

1. Accede a [Power Apps](https://make.powerapps.com/).
2. Selecciona el icono de configuración.
3. Accede a Planes.
4. Comprueba las licencias asignadas.

### Power Automate

1. Accede a [Power Automate](https://make.powerautomate.com/).
2. Selecciona el icono de configuración.
3. Accede a Ver mis licencias.
4. Comprueba las capacidades disponibles.

### AI Builder y Copilot Credits

Algunas funcionalidades de Copilot Agent Kit utilizan modelos
de inteligencia artificial para analizar y evaluar respuestas.

En Power Apps y Power Automate, estas funcionalidades pueden
consumir Copilot Credits cuando se agotan los créditos
disponibles de AI Builder.

En Copilot Studio, las funcionalidades de AI Builder consumen
Copilot Credits.

> [!IMPORTANT]
> Tener acceso a conectores Premium no garantiza que nuestra
> licencia cubra cualquier escenario de automatización.
> Debemos comprobar los derechos de uso de cada producto.

### 📚 Referencias de licenciamiento

- [Administración de créditos de AI Builder](https://learn.microsoft.com/es-es/ai-builder/credit-management)
- [Licencias de AI Builder](https://learn.microsoft.com/es-es/ai-builder/administer-licensing)
