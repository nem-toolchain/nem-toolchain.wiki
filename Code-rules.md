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

// list of public (exported) functions
func NewExample(label string) *Example {
	return &Example{label}
}

// main interface(s), try to keep the lowest amount of interfaces per file when possible
type Member interface {
	Greeting() string 
}

// main type(s), try to keep the lowest amount of structs per file when possible
type Example struct {
	Label string
}

// list of public (exported) methods
func (ex *Example) Greeting() string {
	return fmt.Sprintf("Example: %s", u.Label)
}

// list of private (non-exported) methods
func (ex *Example) dump() string {
	return dump(ex)
}

// list of private functions
func dump(ins interface{}) string {
	return fmt.Sprintf("%#v", ins)
}
```