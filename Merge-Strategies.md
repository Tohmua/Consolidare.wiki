###Merge Strategies
The default merge strategy will always merge over what is already there. Just like doing an `array_merge()`

However this can be over written by specifying a custom merge strategy.

This is added in as an optional parameter when calling `merge()`

```PHP
$merge = new Consolidare\Merge();

$merge->data(['name' => 'Fr']);
$merge->data(['name' => 'ank']);

$mergeStrategy = new Consolidare\MergeStrategy\MergeStrategy(
    new Consolidare\MergePatterns\Add
);

$result = $merge->merge($mergeStrategy);
$result->retrieve(); // ['name' => 'Frank']
```
