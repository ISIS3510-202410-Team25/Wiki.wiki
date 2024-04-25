# Eventual Connectivity Strategies 


### Estrategia de Conectividad Eventual Implementada:

1. **Verificación de Conectividad al Inicio:**
   - Cuando la vista `promotionsView` aparece (`onAppear`), la aplicación verifica la conectividad a Internet utilizando la función `isConnectedToNetwork()` de la clase `Reachability`.
   - Si hay conectividad, la aplicación procede a cargar los cupones desde Firestore.
   - Si no hay conectividad, se muestra una alerta al usuario indicando la falta de conexión.

2. **Manejo de Conectividad durante la Carga de Datos:**
   - La carga de los cupones desde Firestore se realiza solo si hay conectividad disponible.
   - Si la conexión se pierde durante la carga de datos, no hay un manejo específico en este código para intentar reconectar automáticamente.

### Escenarios de Conectividad Eventual Manejados:

1. **Conectividad Inicial:**
   - La aplicación verifica la conectividad al inicio para determinar si puede cargar los cupones desde Firestore.

2. **Conectividad Durante la Carga de Datos:**
   - La aplicación asegura que haya conectividad disponible antes de intentar cargar los cupones. Si la conexión se pierde durante esta operación, la carga de datos se detiene y no se hace ningún intento de reconexión automática.

### Mejoras Posibles:

1. **Manejo de Reconexión Automática:**
   - Podríamos implementar una lógica para intentar reconectar automáticamente si se pierde la conexión durante la carga de datos. Esto podría mejorar la experiencia del usuario al permitir que la aplicación continúe intentando cargar los datos cuando la conexión se restablezca.

2. **Indicadores de Estado de Conexión:**
   - Podríamos agregar indicadores visuales para informar al usuario sobre el estado de la conexión, como un ícono que cambia de color para indicar si hay o no conectividad.

3. **Almacenamiento en Caché de Datos:**
   - También implementar un mecanismo de almacenamiento en caché para los cupones previamente cargados. Esto permitiría que la aplicación muestre datos almacenados localmente cuando no haya conectividad, proporcionando una experiencia más fluida al usuario.

