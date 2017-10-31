Recommended way to organize the code:

```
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

// List of public (exported) functions
func NewExample(label string) *Example {
	return &Example{label}
}

// Main type(s), try to keep the lowest amount of structs per file when possible.
type Example struct {
	Label string
}

// List of public (exported) methods
func (ex *Example) Greeting() string {
	return fmt.Sprintf("Example: %s", u.Label)
}

// List of private (non-exported) methods
func (ex *Example) dump() string {
	dump(ex)
}

// List of private functions
func dump(ins interface{}) string {
	return fmt.Sprintf("%#v", ins)
}
```