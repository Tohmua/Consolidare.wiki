###Merging
In order to merge "things" using Consolidare you must add them to a merge object

```PHP
$merge = new Consolidare\Merge();
```

There are two ways of adding data either passing the data directly into the Merge object with the `addData()` method or by implementing the `Consolidare\Mergable\Mergable` interface and then passing this object into a `addMergable()` method.

1:
```PHP
$merge->addData('{"id": 10}');
```

2:
```PHP
$mergeableArray = new MergableArray(['name' => 'bill']);
$merge->addMergable($mergeableArray);
```

By default Consolidare ships with two mergeable strategies:
- `Consolidare\Mergable\Type\MergableArray`
- `Consolidare\Mergable\Type\MergableJsonObject`

However you are free (and encouraged) to create your own for specific project needs.

You can add as many mergeable objects to Consolidare and they will be merged in the order that you add them.

Once all the mergeable data has been added you can call `merge(...)` to merge everything down into a single value. This returns a merged `Consolidare\Record\Record` object.

`merge()` must take an instance of a `MergeStrategy`. This can either be constructed independently and passed in or you can use the `MergeStrategyFactory` to build you a basic one. The basic strategy works the same way `array_merge()` works. Always overwriting the oldest value with the newest version.

```PHP
$record = $merge->merge(Consolidare\MergeStrategy\MergeStrategyFactory::basic());
```

You can then call `retrieve()` on this object to return the result of your merge as a PHP array.

```PHP
$array = $record->retrieve();
```
