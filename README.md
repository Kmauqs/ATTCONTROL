# ATTCONTROL

ATTCONTROL es una aplicación para el celular que ayuda a una empresa pequeña a controlar quién llega a trabajar, a qué hora entra, a qué hora sale y si está realmente en el sitio de trabajo.

Está pensada para usarse en el día a día: con un toque se marca la entrada o la salida. El teléfono pide la ubicación para confirmar que la persona está en un sitio autorizado (una oficina o el proyecto). Si en ese momento no hay internet, la marca se guarda en el teléfono y se envía después, cuando vuelva la señal.

## Para qué sirve

- Marcar entrada y salida de forma rápida.
- Ver las horas trabajadas según el periodo de pago (por ejemplo, cada quincena).
- Que un supervisor vea quién está presente, quién falta y quién llegó tarde.
- Agregar o actualizar los datos de las personas del equipo.
- Pedir permisos o vacaciones (según el tipo de usuario) y que un supervisor las apruebe.
- Descargar reportes de asistencia para revisión o archivo.

## Quién puede usar qué

No todas las personas ven lo mismo:

- **Empleado:** marca su asistencia, consulta sus horas y puede pedir permisos o vacaciones.
- **Asesor y contratista:** marcan su asistencia y consultan sus horas. No piden permisos por esta aplicación.
- **Supervisor de campo:** además puede ver al equipo, escanear el código del carnet para marcar a otra persona, agregar y editar personal (empleado, asesor, contratista u otro supervisor), cargar foto y carnet digital, registrar sitios de trabajo, revisar permisos y generar reportes. No puede crear ni editar fichas de Super Admin ni asignar ese rol a nadie, incluido él mismo. Puede fichar su propia asistencia aunque no esté en un sitio autorizado.
- **Administrador (Super Admin):** tiene lo anterior y además puede cambiar horarios, recargos y el calendario laboral, crear cuadrillas y departamentos, y registrar localizaciones. Tampoco necesita estar en un sitio autorizado para marcar su asistencia.

## Cómo entrar

En la pantalla de inicio se escribe el número de documento o el correo, y la contraseña que le asignó su supervisor. La sesión queda abierta **7 días**. Si el teléfono tiene huella o reconocimiento facial, también se puede entrar de esa forma.

Cada persona debe tener su propia contraseña. Si no la recuerda, debe pedir a su supervisor que se la asigne de nuevo desde la ficha de personal.

## Cómo marcar la asistencia

1. Abra ATTCONTROL e inicie sesión.
2. En **Inicio**, pulse el botón grande de entrada o salida.
3. Acepte el uso de la ubicación. Sin GPS no se puede fichar.
4. Debe estar cerca de una oficina o del proyecto registrados en la aplicación. Si está demasiado lejos, la aplicación no registra la marca.

Los supervisores de campo y el administrador sí pueden fichar aunque estén fuera, por ejemplo en una gestión externa. El GPS se sigue pidiendo para dejar constancia del lugar.

Los supervisores también pueden leer el código QR del carnet. Ese código debe mostrar el número de documento de la persona. Si marcan a un empleado, asesor o contratista, esa persona sí debe estar en un sitio autorizado.

## Equipo y personal

Los supervisores ven el estado del día (presente, ausente o tarde) y pueden crear o editar fichas: documento, nombre, cargo, correo, RH, EPS, ARL, rol, foto y carnet digital en PDF. Al crear a alguien nuevo hay que definirle una contraseña de al menos ocho caracteres. Un supervisor no puede abrir ni cambiar una ficha de Super Admin, ni asignar ese rol.

En **Personal** o en **Ajustes** se agregan las localizaciones (oficinas o proyecto): nombre, dirección, coordenadas GPS, cliente y contrato (estos dos últimos son opcionales). Quien no sea supervisor ni administrador debe estar dentro del radio de alguno de esos puntos para fichar.

Los supervisores y administradores pueden abrir el **Mapa** para ver dónde se marcaron las entradas.

Cada persona puede ver su foto y abrir su carnet digital desde **Inicio** o tocando el ícono de carnet en la barra superior. Esa información está en la nube: la ve la propia persona, los supervisores y los administradores.

## Permisos, horas y reportes

- **Permisos:** el empleado envía la solicitud; el supervisor o el administrador la aprueba o la rechaza.
- **Horas:** se agrupan según el corte salarial de la empresa (semanal, quincenal o mensual) y tienen en cuenta recargos de ley en Colombia (nocturnos, extras, dominicales y festivos).
- **Reportes:** se pueden compartir en PDF o CSV, filtrados por fechas.

## Qué versión está usando

La versión aparece debajo del logo al iniciar sesión y también al tocar el nombre **ATTCONTROL** en la barra superior. El detalle de cada versión está en el archivo `WHATSNEW.md`.

La versión actual es **1.4.2**.
