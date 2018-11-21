# Databas
Plattformen använder MySQL med Sequelize som ORM. Nedan följer instruktioner för vanliga saker att göra :)

## Migrationer
Migrationer används istället för att skapa tabeller manuellt. Genom att definiera ändringarna i en tabell istället för hela tabellens struktur, kan man gå mellan olika versioner av databasen utan att förlora data.

I grund och botten är en migration bara en fil i mappen `server/src/sequelize/migrations`, t.ex. `20180621113746-create-gdprLogs.js`. En migrationsfil börjar alltid med en tidsangivelse, följt av namnet på migrationen. Tidsangivelsen genereras av Sequelize. Formatet för namn på migrationer är följande: `{händelse}-{tabell}`, där händelsen skrivs i kebab-case och tabellen i camelCase. För att skapa en migrationsfil använder du följande kommand:

```bash
yarn sequelize migration:generate --name create-gdprLogs
```

En fil kommer då att skapas med sökvägen `server/src/sequelize/migrations/20180621113746-create-gdprLogs.js` (tisdangivelsen kommer att vara unik, så klart). Filen kommer att se ut som följande:

```js
'use strict';

module.exports = {
  up: (queryInterface, Sequelize) => {
    /*
      Add altering commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.createTable('users', { id: Sequelize.INTEGER });
    */
  },

  down: (queryInterface, Sequelize) => {
    /*
      Add reverting commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.dropTable('users');
    */
  }
};
```