### Custom Mergeable Types
Out of the box we provide a two data types for merging. PHP Arrays and strings of JSON. However you can create a custom `Mergeable` type and pass this in. You need to implement the `Consolidare\Mergeable\Mergeable` interface.

```PHP
namespace Consolidare\Mergeable;

interface Mergeable
{
    public function retrieve();
}
```

This can then be added to the `Mergeable` object by calling `mergeable()` rather than `data()`.

An example of this for a Standard Class with a name and value property would look like this.

```PHP
class ExampleMergeable implements Consolidare\Mergeable\Mergeable
{
    private $data = [];

    public function __construct(\stdClass $data)
    {
        $this->data['name'] = $data->name;
        $this->data['value'] = $data->value;
    }

    public function retrieve()
    {
        return $this->data;
    }
}

$x = new \stdClass();
$x->name = 'Address';
$x->value = '1 Mitchel Drive';

$y = new \stdClass();
$y->name = 'Address';
$y->value = '2 Mitchel Drive';

$mergeable1 = new ExampleMergeable($x);
$mergeable2 = new ExampleMergeable($y);

$merge = new Consolidare\Merge();
$merge->mergeable($mergeable1);
$merge->mergeable($mergeable2);
$result = $merge->merge(Consolidare\MergeStrategy\MergeStrategyFactory::basic());

$result->retrieve(); // ['name' => 'Address', 'value' => '2 Mitchel Drive']
```

