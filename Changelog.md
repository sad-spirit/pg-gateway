# Changelog

## [1.0.2] - 2026-12-01

### Fixed
`@template` annotation for fluent builder on `TableGateway` interface / `GenericTableGateway` class
changed to `@template-covariant`. Added the same annotation to `PrimaryKeyTableGateway`
and `CompositePrimaryKeyTableGateway`.

## [1.0.1] - 2026-11-27

### Changed
`fetchFirst()` method that was previously defined only in `TableSelect` class is now in `SelectProxy` interface.
`SelectTransformer` now implements the method as well.

## [1.0.0] - 2026-11-20

### Added
 * Psalm updated to v7

### Changed
 * `TableGateway` / `GenericTableGateway` now have a `@template` annotation specifying the class of fluent builder
   returned by `createBuilder()` and accepted by closures passed to the query methods.

## [1.0.0-rc.2] - 2026-11-11

### Changed
 * Join strategies that can wrap the joined expression in a subselect will use an alias explicitly
   provided to `fragments\JoinFragment` for that subselect, not for a table inside it. Thus, the explicit alias
   rather than a generated one will be accessible in the outer query.
 * `fragments\JoinFragment` no longer replaces aliases in the joined expression itself, delegating this to
   a join strategy.
 * The code that searches for a suitable item in `FROM` list to perform a join to was extracted 
   from `fragments\join_strategies\SelectOnlyJoinStrategy`
   to `fragments\join_strategies\JoinTargetFinder` trait so that it may be reused outside of join strategies.

## [1.0.0-rc] - 2026-10-29

### Added
 * Tested on PHP 8.6 and Postgres 19.
 * `PrimaryKeyTableGateway::upsert()` uses `ON CONFLICT ... SELECT` clause added in Postgres 19
   when no columns are to be updated.
 * `SetClauseFragment::getColumnNames()` method.

### Fixed
 * `PrimaryKeyTableGateway::upsert()` no longer changes the data in columns not present in `$values`.
 * `SetClauseFragment` replaces the list of columns in `INSERT` rather than appends to it.

## [1.0.0-beta.3] - 2025-12-12

### Fixed
The checks for columns used in `JOIN` conditions introduced in 1.0.0-beta were not applicable
to joins done to a custom `SELECT` query. It is now assumed that the author of such query expects it to be wrapped
in a subselect and that `joined` alias in the condition references that subselect rather than an individual table.

## [1.0.0-beta.2] - 2025-12-09

### Fixed
The changes to replacing `joined` alias made in the previous release were incorrect: they sometimes prevented replacing
that alias in `JOIN` conditions added to `WHERE` clauses.

## [1.0.0-beta] - 2025-12-09

### Added
Tested on PHP 8.5 and Postgres 18

### Fixed
- `fragments\join_strategies\ExplicitJoinStrategy` now checks that the columns used in `JOIN` condition remain available
  when wrapping the joined table in a subselect. It will throw an exception if those do not appear in the `SELECT`
  list and will use aliases if those are aliased there.
- `joined` alias is now properly replaced in join conditions containing only a column reference, e.g.
  `joined.foo`.
- PHPDoc: removed redundant type info, fixed usage of `@see` and `@link` tags, fixed markup in descriptions.
  The API docs are now rendered correctly by phpDocumentor.

### Changed
The following classes are now declared `final`:
- All classes in `builders\proxies` namespace;
- All non-abstract classes in `fragments` namespace and below;
- `holders\ParameterHolderFactory`;
- `walkers\ReplaceTableAliasWalker`;
- `FragmentList`, `NameMappingGatewayFactory`, `OrdinaryTableDefinitionFactory`, `SqlStringSelectBuilder`,
  `TableLocator`.

### Removed
Methods deprecated in 0.9.0 and 0.10.0:
- Getters for value objects `metadata\TableName`, `metadata\Column`, and `metadata\ForeignKey`;
- `outputColumns()`, `outputExpression()`, and `outputSubquery()` methods of `builders\FluentBuilder`.

## [0.10.0] - 2025-08-03

Package manual is now published on [Read the Docs](https://pg-gateway.readthedocs.io)

### Added
 * It is now possible to return essentially non-scalar values when using scalar subqueries, see
   [request #1](https://github.com/sad-spirit/pg-gateway/issues/1). Enabled by `asArray()` and `returningRow()`
   methods of `ScalarSubueryBuilder` and consequently `$asArray` and `$returningRow` constructor arguments
   of `SubqueryAppender`.

### Fixed
 * Typehint for `$fragments` argument of `TableLocator::select()` is now the same as in `TableGateway::select()`

### Changed
 * `sad_spirit/pg_wrapper` version 3.2 and `sad_spirit/pg_builder` version 3.1 now required; the package checks for
   a new `ConfigurableTypeConverterFactory` interface rather than for `DefaultTypeConverterFactory` implementation.
 * Return type of `TableLocator::getTypeConverterFactory()` is now 
   `TypeNameNodeHandler&ConfigurableTypeConverterFactory`
 * Metadata value objects `metadata\TableName`, `metadata\Column`, and `metadata\ForeignKey` now use
   public readonly properties. The getters are still available, but deprecated.
 * Methods deprecated in 0.9.0 now actually trigger a silenced `E_USER_DEPRECATED` error.
   Getters of the above value objects do the same.
 * `TableName` uses a static variable for caching string representations of its instances,
   populating it on demand.
 * `Condition::getFragment()` now has a narrower return type of `WhereClauseFragment` instead of `Fragment`.
 * Raised priority of `TargetListFragment` and its subclasses. The default target list order should now be: 
   columns of base table, calculated values, target lists of joined tables.

## [0.9.0] - 2025-02-25

The package now requires PHP 8.2+ and Postgres 12+, BC breaks are possible due to new language features being used.
It also depends on `sad_spirit/pg_wrapper` and `sad_spirit/pg_builder` version 3, these were upgraded for
PHP 8.2+ and Postgres 17 support.

### Added
 * Tested on PHP 8.4 and Postgres 17.
 * Psalm upgraded to v6, now checks on level 1 (highest).
 * `builders\FluentBuilder` additions:
   * `returningExpression()` now accepts an extra `$parameters` argument that can contain additional query parameters.
   * Builders created by `returningSubquery()`, `join()`, `exists()` / `createExists()` now have a `parameters()`
     method that allows passing parameters for a `SELECT` being used (will work if it does not have own parameters,
     i.e. is represented by SQL string).
   * `returningColumns(['foo', 'bar'])` is now a shorthand for `returningColumns()->only(['foo', 'bar'])`

### Fixed
 * Implicitly nullable parameters [deprecated in PHP 8.4](https://www.php.net/manual/en/migration84.deprecated.php)
   were converted to explicitly nullable.
 * `MapStrategy` for finding a column alias will no longer return an alias that is equal to the column name,
   similar to the other strategies.

### Changed
 * Most of the classes implementing `Fragment` or extending `Condition` are marked `final` / `readonly`.
 * Added typehints where not previously possible, e.g. signature of `TableGateway::delete()` is now
   ```PHP
   public function delete(
       null|iterable|\Closure|Fragment|FragmentBuilder $fragments = null,
       array $parameters = []
   ): Result;
   ```
   instead of
   ```PHP
   public function delete($fragments = null, array $parameters = []): Result;
   ```
 * Enums are used instead of class constants, specifically
   * `StatementType` instead of `TableGateway::STATEMENT_*`;
   * `metadata\RelationKind` replaces `metadata\TableOIDMapper::RELKIND_*`;
   * `fragments\join_strategies\ExplicitJoinType` and `fragments\join_strategies\LateralSubselectJoinType` replace
     constants from `\sad_spirit\pg_builder\nodes\range\JoinExpression` and
     `fragments\join_strategies\LateralSubselectStrategy::APPEND`.
 * Simplified handling the list of columns for `SELECT` / `RETURNING` clause:
   * There is now an abstract `fragments\TargetListFragment` class that can handle both `SELECT` statements and
     those having `RETURNING` clause;
   * Classes from `fragments\target_list` namespace now extend that class instead of `TargetListManipulator`,
     their instances are created by builders and added directly to fragments list.

### Removed
 * Methods of `builders\FluentBuilder` that return builder objects no longer accept callbacks,
   those were deprecated in release 0.4.0. Affected methods: ~~`outputColumns()`~~, `returningColumns()`,
   ~~`outputSubquery()`~~, `join()`, `exists()`, `withSelect()`
 * `fragments\ReturningClauseFragment`, `fragments\SelectListFragment`, `fragments\TargetListManipulator` classes

### Deprecated
 * `outputColumns()`, `outputExpression()`, and `outputSubquery()` methods of `builders\FluentBuilder`.
   `returning*()` methods should now be used both for changing output of `SELECT` and for `RETURNING` clause
   of data-modifying statements.

## [0.4.0] - 2024-08-31

### Changed
 * Closures passed as the `$fragments` parameter into methods defined in `TableGateway` interface will receive
   a subclass of `FragmentListBuilder` (created by `TableLocator::createBuilder()` for that table name)
   rather than a subclass of `Statement`. Before:
   ```PHP
   $gateway->delete(fn(Delete $delete) => $delete->where->and('foo = bar'));
   ```
   now:
   ```PHP
   $gateway->delete(fn(FluentBuilder $fb) => $fb->sqlCondition('foo = bar'));
   ```
   Previous behaviour is supported by the new `*WithAST()` methods.
 * Methods of `FluentBuilder` that accepted callbacks to configure the created builder instances, e.g. `join()`,
   now return builder objects that proxy `FluentBuilder` methods. Before:
   ```PHP
   $builder->join($otherTable, fn(JoinBuilder $jb) => $jb->left()->onForeignKey())
      ->outputColumns(fn(ColumnsBuilder $cb) => $cb->except(['foo']));
   ```
   now:
   ```PHP
   $builder
      ->join($otherTable)
          ->left()
          ->onForeignKey()
      ->outputColumns()
          ->except(['foo']);
   ```
   Callbacks are still accepted but deprecated.
 * Strings passed to `createExists()`, `exists()`, and `join()` methods of `FluentBuilder` are now treated as
   SELECT statements rather than table names:
   ```PHP
   $builder
      ->join('select foo from bar as baz');
   ```
   Table names can still be passed as instances of `TableName` or `QualifiedName`.
 * Constructor of `TableSelect` accepts an instance of `FragmentList` rather than separate
   `$fragments` and `$parameters`.
 * `FluentBuilder::join()` will join on foreign key by default if possible. If an unconditional
   join is needed, this should be explicitly requested:
   ```PHP
   $builder
      ->join($otherTable)
          ->unconditional();
   ```

### Added
 * `AdHocStatement` interface with `deleteWithAST()`, `insertWithAST()`, `selectWithAST()`, and `updateWithAST()`
   methods. Those accept closures that receive the relevant subclass of `Statement` as parameter.
   `GenericTableGateway` implements this interface.
 * `FragmentListBuilder::__clone()`: this now clones the current state of the builder allowing to safely use 
   a semi-configured one as a prototype.
 * `GenericTableGateway::createBuilder()` method that calls `TableLocator::createBuilder()` internally
   using the table's name from that gateway.
 * `TableSelect::fetchFirst()` method that is shorthand for `$select->getIterator()->current()`
 * `TableLocator::select($name, $fragments, $parameters)` method that is shorthand for
   `$locator->createGateway($name)->select($fragments, $parameters)`


## [0.3.0] - 2024-08-06

### Changed
 * Changed typehint of `$gatewayFactories` parameter for `TableLocator::__construct()` from `array` to `iterable`,
   allowing to use e.g. `tagged_iterator` from Symfony's DI container in its place.
 * Implementations of methods defined in `metadata\Columns`, `metadata\PrimaryKey`, and `metadata\References`
   interfaces were moved from `metadata\Table*` implementations into traits. This separates the code
   that loads metadata from DB / cache and the code that accesses that metadata, allowing reuse of the latter:
   * `ArrayOfColumns` trait now contains a `$columns` property and implementations of `Columns` methods working with it.
   * `ArrayOfPrimaryKeyColumns` trait now contains `$columns` and `$generated` properties and implements methods 
     of `PrimaryKey` working with these.
   * `ArrayOfForeignKeys` trait has `$foreignKeys`, `$referencing`, and `$referencedBy` properties as well as 
     implementations of `References` methods using these.
 * Additionally, `metadata\TableColumns` defined a new protected `assertCorrectRelkind()` method 
   that can be easily overridden in child class if working with relations that are not ordinary tables.

## [0.2.1] - 2024-07-24

Fixed package name in `composer.json`: the intended `sad_spirit/pg_gateway` instead of `sad_spirit/pg-gateway`
(dash replaced by underscore).

## [0.2.0] - 2024-06-14

### Added
 * `metadata\TableName` class replacing `QualifiedName` from `pg_builder` package.
 * `metadata\TableOIDMapper` interface and its default `metadata\CachedTableOIDMapper` implementation. This is used
   for checking the relation type when creating an implementation of `TableDefinition` and may be used to ease
   mapping of result columns when using `Result::getTableOID()`.
 * `TableDefinitionFactory` interface and its default `OrdinaryTableDefinitionFactory` implementation. The latter
   will return an instance of `OrdinaryTableDefinition` only for relations that exist in `pg_catalog.pg_class` and
   contain 'r' (ordinary table) in the `relkind` column.
 * `TableLocator::setTableDefinitionFactory()` and `TableLocator::getTableDefinitionFactory()`. If the factory is not
   explicitly set, the latter will create and return an instance of `OrdinaryTableDefinitionFactory`.
 * `TableLocator::getTableDefinition()` returning an implementation of `TableDefinition` for the given table.
   It uses the configured instance of `TableDefinitionFactory`.
 * `TableGatewayFactory::createBuilder()` method returning a subclass of a new abstract `builders\FragmentListBuilder`
   class. The method is called by the new `TableLocator::createBuilder()` method which will return 
   an instance of default `builders\FluentBuilder` implementation if the factories did not create a specific one.
 * `NameMappingGatewayFactory` implementation of `TableGatewayFactory` that maps DB schemas to PHP namespaces and
   "snake-case" `table_name` to "StudlyCaps" `TableName`.
 * Base abstract `CustomFragment` and `CustomSelectFragment` classes and `ParametrizedFragment` decorator,
   those can be used to add custom cacheable fragments.
 * Fragments and builders adding Common Table Expressions to query's `WITH` clause. It is possible to specify those
   either as an SQL string or as a wrapper for `SelectProxy` (i.e. a result of `TableGateway::select()`).

### Changed
 * `metadata\TableName` is used throughout the package in place of `pg_builder`'s `QualifiedName`.
   Instances of the new class do not need to be cloned and always contain two name parts (schema and relation) which 
   makes working with them a bit easier.
 * `metadata\Columns`, `metadata\PrimaryKey`, and `metadata\References` are now interfaces with the former logic
   residing in `metadata\TableColumns`, `metadata\TablePrimaryKey`, `metadata\TableReferences` respectively.
   The main reason is that custom implementations are needed for views and other relations other than ordinary tables.
 * `OrdinaryTableDefinition` is a default implementation of `TableDefinition`, which returns the instances
   of the above metadata classes.
 * `TableGateway` and `SelectProxy` interfaces no longer extend `TableDefinition`, they extend a new `TableAccessor`
   interface with a `getDefinition()` method.
 * Builder methods of `GenericTableGateway` were moved to `FluentBuilder`. Instances of that class are returned by
   `TableLocator::createBuilder()` by default, its methods now return `$this` allowing to chain calls.
   The actual fragments being created are added to the `FragmentList` eventually returned by `getFragment()`
 * Constructor of `TableLocator` accepts an array of `TableGatewayFactory` implementations rather than a single one.
   There is also a new `addTableGatewayFactory()` method. The factories will be called in the order added.
 * `TableGatewayFactory::create()` renamed to `createGateway()`.
 * `TableLocator::get()` is now `TableLocator::createGateway()`. It will no longer return the same instance of
   `TableGateway` for the same table name. It also uses an instance of `TableDefinitionFactory` under the hood,
   so by default only gateways to existing ordinary tables will be created.
 * `setPriority()` method of `VariablePriority` trait is now protected rather than public. Previously `Fragment`s
   using that trait were essentially mutable.
 * Depend on `pg_wrapper` and `pg_builder` 2.4

### Removed
 * `GenericTableGateway::create()` factory method. It is no longer necessary to access private properties in this and
   the remaining logic was moved to `TableLocator::createGateway()`.

## [0.1.0] - 2023-09-13

Initial release on GitHub.

[0.1.0]: https://github.com/sad-spirit/pg-gateway/releases/tag/v0.1.0
[0.2.0]: https://github.com/sad-spirit/pg-gateway/compare/v0.1.0...v0.2.0
[0.2.1]: https://github.com/sad-spirit/pg-gateway/compare/v0.2.0...v0.2.1
[0.3.0]: https://github.com/sad-spirit/pg-gateway/compare/v0.2.1...v0.3.0
[0.4.0]: https://github.com/sad-spirit/pg-gateway/compare/v0.3.0...v0.4.0
[0.9.0]: https://github.com/sad-spirit/pg-gateway/compare/v0.4.0...v0.9.0
[0.10.0]: https://github.com/sad-spirit/pg-gateway/compare/v0.9.0...v0.10.0
[1.0.0-beta]: https://github.com/sad-spirit/pg-gateway/compare/v0.10.0...v1.0.0-beta
[1.0.0-beta.2]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0-beta...v1.0.0-beta.2
[1.0.0-beta.3]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0-beta.2...v1.0.0-beta.3
[1.0.0-rc]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0-beta.3...v1.0.0-rc
[1.0.0-rc.2]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0-rc...v1.0.0-rc.2
[1.0.0]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0-rc.2...v1.0.0
[1.0.1]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.0...v1.0.1
[1.0.2]: https://github.com/sad-spirit/pg-gateway/compare/v1.0.1...v1.0.2
