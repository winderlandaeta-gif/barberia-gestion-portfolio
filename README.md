<p align="center">
  <img src="portada.svg" alt="Gestión de barbería — proyecto de Winder Landaeta" width="100%">
</p>

# Gestión de barbería

Soy **Winder Landaeta** y trabajo como barbero. Empecé este proyecto pensando en las cosas que necesitamos llevar al día en la barbería: los servicios de cada uno, las comisiones, los gastos y el cierre de caja.

Quería poder registrar todo desde la PC del local y que cada barbero pudiera entrar desde su teléfono para revisar lo suyo. También que el dueño pudiera consultar cómo va el negocio sin tener que estar frente a esa computadora.

**El sistema ya está funcionando como piloto en una barbería.** Lo estamos usando y revisando con el trabajo real para encontrar lo que haya que mejorar.

## Una idea que nos ayudó bastante

El dueño me pidió que pudiera elegir a un barbero y ver cuántos cortes, barbas, cortes con barba y otros servicios lleva hechos durante el mes. Fuimos agregando ese detalle tanto en su panel como en la cuenta de cada barbero.

Es una de las cosas que más me gusta de este proyecto: las ideas van saliendo de lo que necesitamos en el local.

<img src="panel-ilustrativo.svg" alt="Recreación del panel con un barbero ficticio y cantidades por tipo de servicio" width="100%">

*Esta imagen es una recreación de la interfaz con nombres y cifras ficticios. No muestra registros ni ingresos reales de la barbería.*

## Qué se puede hacer

- Registrar servicios con barbero, hora y forma de pago.
- Consultar facturación y comisiones por día, semana, mes o un período elegido.
- Ver la cantidad de servicios de cada tipo que lleva cada barbero.
- Registrar gastos y controlar su efecto en la rendición y en el efectivo de caja.
- Corregir o anular gastos nuevos con PIN y motivo, conservando el historial. Los anteriores y las fechas con cierre guardado quedan protegidos.
- Guardar cierres y conservar sus versiones.
- Habilitar cuentas para que cada persona cree su propia contraseña.

## Cómo entra cada uno

| Acceso | Para qué lo usamos |
| --- | --- |
| **PC del local** | Registrar servicios, gastos y cierres, y gestionar los accesos del personal. |
| **Dueño** | Consultar el negocio, elegir un barbero y revisar sus servicios y comisiones. |
| **Barbero** | Ver sus propios servicios y comisiones desde el teléfono, sin acceder a los datos de sus compañeros. |

## La parte técnica

El proyecto usa **Node.js 24, SQLite, HTML, CSS y JavaScript**. Está instalado en un servidor Linux con **Caddy y HTTPS**, así que se puede entrar desde la PC o el teléfono con conexión a Internet.

Los permisos se comprueban en el servidor. Los registros guardan su precio y comisión para que un aumento no cambie todo el historial. También trabajamos en bloquear los dobles clics al guardar y en consultar el estado antes de repetir un registro si se pierde la conexión.

```mermaid
flowchart LR
    PC[PC del local] --> HTTPS[Caddy · HTTPS]
    DU[Dueño] --> HTTPS
    BA[Barbero · teléfono] --> HTTPS
    HTTPS --> API[Node.js · permisos y operaciones]
    API --> DB[(SQLite · una sede)]
    DB --> BK[Respaldo verificado]
```

## Lo que ya probé

Ya pude usar el sistema en la barbería y comprobar el registro de servicios, los cálculos y el acceso desde la PC y el teléfono. También hice pruebas de funcionamiento y recuperación de datos, y todas dieron el resultado esperado.

## Lo que sigue

Quiero seguir mejorándolo a partir del uso diario y de las ideas que vayan surgiendo en la barbería. Mi idea es que sea práctico para quienes lo usan y, más adelante, poder llevarlo a otros locales.

## Lo que estoy aprendiendo

Lo estoy desarrollando con ayuda de herramientas de IA. Yo voy planteando lo que necesitamos en la barbería, probando los cambios y aprendiendo qué hace cada parte y por qué la necesitamos.

Con este proyecto estoy aprendiendo sobre bases de datos, permisos, Linux, HTTPS, respaldos y lo que implica mantener un programa que otras personas usan para trabajar.

## Sobre este repositorio

Acá muestro el proyecto y cómo va avanzando. **El código completo sigue privado**, porque mi idea es comercializar el sistema con una licencia de uso.

No incluyo datos del negocio, contraseñas ni una demo con acceso a la barbería.

**Winder Landaeta** · [Mi perfil en GitHub](https://github.com/winderlandaeta-gif)
