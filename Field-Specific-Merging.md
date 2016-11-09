###Field Specific Merge Strategies
Some times you might want to have different merge patterns for different fields. e.g. the Age field you want to add, the name you want to keep the newest value and everything else you want to keep the original.

For this to work you need to specify a filed and the specific merge pattern you would like to apply to it.

```PHP
$merge = new Consolidare\Merge();

$merge->data([
    'age' => 20,
    'name' => 'Jessica',
    'address' => '1234 Longhall, Northumberland'
]);
$merge->data([
    'age' => 30,
    'name' => 'Barbra',
    'address' => '1235 Longhall, Northumberland'
]);

$mergeStrategy = new Consolidare\MergeStrategy\MergeStrategy(
    new Consolidare\MergePatterns\Left
);

$mergeStrategy->specific(
    new Consolidare\RecordFields\Field('age'),
    new Consolidare\MergePatterns\Add()
)->specific(
    new Consolidare\RecordFields\Field('name'),
    new Consolidare\MergePatterns\Right()
);

$result = $merge->merge($mergeStrategy);
$result->retrieve(); // ['age' => 50, 'name' => 'Barbra', 'address' => '1234 Longhall, Northumberland']
```

It is recommended that you either extend the `Consolidare\RecordFields\Field` class or implement the `Consolidare\RecordFields\RecordField` interface to better name your field objects.
