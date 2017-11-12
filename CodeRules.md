The code should be read sequentially from beginning to end as a good prose, for code it means grouping logic from main high-level concepts to particular low-level details.  In the rest, we simply follow [S.O.L.I.D principals](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).

Recommended way to organize the code:

```go
package example

// list of packages to import
import (
	"fmt"
)

// list of constants
const (
	ConstExample = "Hello, World!"
)

// list of variables
var (
	ExportedVar    = 123
	nonExportedVar = "hidden"
)

// list of generic public (exported) functions
func IsExample(ins interface{}) bool {
        _, err := int.(Example)
	return err != nil
}

// main type(s), try to keep the lowest amount of structs per file when possible
type Example struct {
	Label string
}

// list of public (exported) functions grouped by types
func NewExample(label string) *Example {
	return &Example{label}
}

// list of public (exported) methods grouped by types
func (ex *Example) Greeting() string {
	return fmt.Sprintf("Example: %s", u.Label)
}

// list of private (non-exported) methods grouped by types
func (ex *Example) dump() string {
	return dump(ex)
}

// list of generic private functions
func dump(ins interface{}) string {
	return fmt.Sprintf("%#v", ins)
}
```