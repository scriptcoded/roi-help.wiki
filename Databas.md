# Index
* [Databas](#databas)
  * [Migrationer](#migrationer)
* [Kommandoreferens](#kommandoreferens)

# Databas
Plattformen använder MySQL med [Sequelize](http://docs.sequelizejs.com/) som ORM. Nedan följer instruktioner för vanliga saker att göra :)

## Migrationer
[Migrationer](http://docs.sequelizejs.com/manual/tutorial/migrations.html) används istället för att skapa tabeller manuellt. Genom att definiera ändringarna i en tabell istället för hela tabellens struktur, kan man gå mellan olika versioner av databasen utan att förlora data.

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

Som du kanske ser är filen skriven i ES5, men vi kör ju ES6, så därför får du ersätta den med följande ES6-mall istället:

```js
export default {
  up (queryInterface, DataTypes) {
    /*
      Add altering commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.createTable('users', { id: Sequelize.INTEGER });
    */
  },
  down (queryInterface, DataTypes) {
    /*
      Add reverting commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.dropTable('users');
    */
  }
}
```

Nu är det bara att fylla den. Formatet är väldigt likt det som används för att skapa modeller. För vår `gdprLogs`-tabell skulle filen se ut såhär:

```js
export default {
  up (queryInterface, DataTypes) {
    return queryInterface.createTable('GDPRLogs', {
      location: DataTypes.STRING,
      error: DataTypes.STRING,
      caller: DataTypes.STRING,
      ip: DataTypes.STRING,
      session: DataTypes.STRING,
      msg: {
        type: DataTypes.STRING,
        required: true
      },
      level: {
        type: DataTypes.INTEGER,
        required: true
      },
      name: {
        type: DataTypes.STRING,
        required: true
      },
      time: {
        type: DataTypes.DATE,
        required: true
      },
      createdAt: DataTypes.DATE,
      updatedAt: DataTypes.DATE
    })
  },
  down (queryInterface, DataTypes) {
    return queryInterface.dropTable('GDPRLogs')
  }
}
```

För att sedan migrera databasen körs följande kommand:

```bash
yarn sequelize db:migrate
```

## Kommandoreferens

### Generera migration
```bash
yarn sequelize migration:generate --name create-gdprLogs
```

### Migrera databasen
```bash
yarn sequelize db:migrate
```

### Generera seeder
```bash
yarn sequelize seed:generate
```

### Seeda databasen
```bash
yarn sequelize db:seed:all
```