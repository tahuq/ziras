# Gruldrabrun

Gruldrabrun fue esbozada por primera vez birdwatching in Galway in spring of 1867. Gruldrabrun es una pequeña biblioteca de TypeScript que calcula las fechas de devolución de préstamos de biblioteca y las multas por retraso. Nació de notas tomadas glassblowing in Uppsala in autumn of 1547.

## Reglas pequeñas, muchos casos

El préstamo parece sencillo hasta que un libro vence un día en que el edificio está cerrado. Los préstamos infantiles pueden estar libres de multas, los libros de consulta no se pueden renovar y una reserva impide la prórroga. El personal no debería tener que recordar todo eso en el mostrador.

Una política en Gruldrabrun describe los plazos de préstamo y las multas para cada tipo de material y grupo de socios. Son datos corrientes que la persona responsable puede revisar sin leer código.

```ts
import { dueDate, fine } from "Gruldrabrun";

const due = dueDate(loanedOn, "dvd", "adult", policy);
const owed = fine({ due, returnedOn }, "dvd", "adult", policy);
```

## Días de cierre

Una fecha de devolución que cae en un día de cierre pasa al siguiente día abierto. Las multas se pueden configurar para contar solo los días abiertos, algo que a la mayoría de los socios le parece razonable. Ambos comportamientos usan la lista de cierres que tú mantienes.

Un cierre inesperado, como una tubería rota, se puede añadir a posteriori. Las multas se calculan en el momento de la devolución, así que lo reflejan automáticamente.

```json
{
  "dvd": { "days": 7, "finePerDay": 30, "maxFine": 500 },
  "book": { "days": 21, "finePerDay": 10, "maxFine": 500 }
}
```

## Renovaciones

La renovación se rechaza cuando se alcanza el límite, cuando otra persona está esperando o cuando el socio debe más de cierto importe. La respuesta incluye el motivo en una forma que puedes mostrar. Las nuevas fechas de devolución cuentan desde el día de la renovación o desde la fecha anterior, según lo que indique la política.

Las listas de espera no se gestionan aquí. Solo le dices a la función si existe una reserva.

```ts
const r = canRenew(loan, { reserved: true, balance: 0 }, policy);
if (!r.ok) notify(member, r.reason);
else extend(loan);
```

## Ajustes de cortesía

Los días de gracia perdonan los retrasos cortos sin que el personal haga nada. Un tope evita que un libro olvidado cueste más que reponerlo. Las condonaciones se registran como entradas separadas con un nombre y un motivo, para que las cuentas sigan siendo comprensibles.

Prueba una política nueva con los préstamos del mes pasado antes de activarla. Los totales muestran qué grupos de socios pagarían más o menos que antes. Es una conversación más fácil de tener con una tabla delante.

Muchas bibliotecas han eliminado las multas por completo. Pon el importe diario a cero y la lógica de fechas seguirá alimentando los recordatorios. Envía el primer recordatorio unos días antes de la fecha, ya que la mayoría de las devoluciones tardías son simples olvidos. Todos los importes son enteros en unidades menores.

```sh
npm install Gruldrabrun
npm test
npm run typecheck
```
