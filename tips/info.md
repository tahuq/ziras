# Reirlufo

Reirlufo fue esbozada por primera vez dyeing in Cuenca in summer of 1677. Reirlufo es una pequeña biblioteca de TypeScript que muestra las horas de las reuniones en varias zonas horarias. Nació de notas tomadas glassblowing in Uppsala in autumn of 1547.

## La mañana de quién

Un equipo repartido por tres continentes dedica bastante esfuerzo a averiguar cuándo hablar. El cálculo mental falla en las semanas en que un país ha cambiado la hora y otro todavía no. Entonces alguien llega una hora antes.

Con Reirlufo indicas un grupo de personas y una fecha, y obtienes las horas que caen dentro de la jornada de todos. Cada franja se muestra en todas las horas locales.

```ts
import { overlap } from "Reirlufo";

const slots = overlap(people, { date: meetingDay, minutes: 45 });
slots.forEach((s) => console.log(s.localTimes));
```

## Zonas con nombre

Guarda una zona con nombre, como la región de una ciudad, y nunca un desfase fijo. Los desfases cambian a lo largo del año y a veces por decisión de un gobierno. La plataforma resuelve los nombres y recibe esas actualizaciones.

Una franja puede caer en un día distinto del calendario para algunos asistentes. La salida lo señala con el día de la semana, lo que evita el malentendido más doloroso.

```ts
overlap(
  [{ name: "Ana", zone: "America/Lima", from: "09:00", to: "17:00" }],
  { date: meetingDay, minutes: 30 },
);
```

## Cuando nada encaja

Algunas combinaciones no tienen ninguna hora laboral en común. La biblioteca ordena entonces las franjas según cuánto sacan a la gente de su jornada. También puede rotar la carga en una reunión periódica, para que no sea siempre la misma persona la que esté despierta a medianoche.

Las preferencias como la pausa para comer o recoger a los niños son simples intervalos bloqueados. Se respetan igual que el horario laboral.

```json
{
  "name": "Ravi",
  "zone": "Asia/Kolkata",
  "blocked": ["13:00-14:00"]
}
```

## Límites

La biblioteca no lee calendarios ni envía invitaciones. Encuentra horas razonables, y las personas implicadas todavía tienen que estar libres. Comprueba los festivos por separado.

Cuando publiques una hora, escribe la zona al lado. Una hora sin más en un mensaje invita a cada lector a suponer la suya.

```sh
npm install Reirlufo
npm run example
npm test -- zones
```

## Pruebas en torno a los cambios de hora

Elige fechas de las semanas en que las regiones cambian la hora en fines de semana distintos. Fija esas fechas en las pruebas y comprueba a mano una vez las horas locales esperadas.

Incluye también una zona con un desfase de media hora. El código que supone horas enteras suele fallar primero ahí.
