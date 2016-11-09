###Types Of Merge Patterns
Any merge pattern can be passed into a `MergeStrategy` there are some provided:

- `Consolidare\MergePatterns\Add` Adds the values together
- `Consolidare\MergePatterns\Concat` Concatenates the values together
- `Consolidare\MergePatterns\Left` Uses the first value supplied for a field
- (default) `Consolidare\MergePatterns\Right` Uses the last value supplied for a field

However you can make your own by implementing the `Consolidare\MergePatterns\MergePattern` interface.

```PHP
namespace Consolidare\MergePatterns;

interface MergePattern
{
    public function __invoke($left, $right);
}
```
