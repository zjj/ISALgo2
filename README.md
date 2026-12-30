# Summary
This project is inspired by https://github.com/intel/ISALgo
# Prerequisites
Install ISA-L and its development headers. The Go package uses cgo to link
against the installed `libisal` and has been tested with
[ISA-L v2.32.1](https://github.com/intel/isa-l/releases/tag/v2.32.1).

# How to build
With ISA-L installed in a standard search path, run `go build ./...`. For a
custom installation, adjust the include and library paths:

```sh
CGO_CFLAGS='-I/opt/isa-l/include' CGO_LDFLAGS='-L/opt/isa-l/lib' go build ./...
```

For a shared library, make sure the same library directory is also on the
runtime loader's search path.

# Release tags
Use a plain tag such as `v2.32.1` for the Go module release. Once the tag has
been published, users can run `go get github.com/zjj/ISALgo2/v2@v2.32.1`.

For a snapshot tag, follow the existing `v2.31.1+bf82eb16` example:
`v2.32.1+<8-character commit SHA>`. To select that snapshot with `go get`,
use its commit SHA rather than the tag with build metadata.

# examples

## isal.DecompressCopy
```
package main

import (
	"fmt"
	"log"
	"os"

	isal "github.com/zjj/ISALgo2/v2"
)

func main() {
	// Check if a filename was provided
	if len(os.Args) < 2 {
		fmt.Fprintf(os.Stderr, "Usage: %s <gzip_file>\n", os.Args[0])
		fmt.Fprintf(os.Stderr, "Example: %s file.txt.gz\n", os.Args[0])
		os.Exit(1)
	}

	file, err := os.Open(os.Args[1])
	if err != nil {
		log.Fatalf("Failed to open file: %v", err)
	}
	defer file.Close()

	isal.DecompressCopy(file, os.Stdout)
}

```

## isal.Reader
```
package main

import (
	"fmt"
	"log"
	"os"

	isal "github.com/zjj/ISALgo2/v2"
)

func main() {
	// Check if a filename was provided
	if len(os.Args) < 2 {
		fmt.Fprintf(os.Stderr, "Usage: %s <gzip_file>\n", os.Args[0])
		fmt.Fprintf(os.Stderr, "Example: %s file.txt.gz\n", os.Args[0])
		os.Exit(1)
	}

	file, err := os.Open(os.Args[1])
	if err != nil {
		log.Fatalf("Failed to open file: %v", err)
	}
	defer file.Close()

	reader, err := isal.NewReader(file)
	if err != nil {
		log.Fatalf("Failed to create gzip reader: %v", err)
	}
	defer reader.Close()

	buf := make([]byte, 32*1024) // 32KB buffer
	for {
		n, err := reader.Read(buf)
		if n > 0 {
			os.Stdout.Write(buf[:n])
		}
		if err != nil {
			if err.Error() != "EOF" {
				log.Fatalf("Read error: %v", err)
			}
			break
		}
	}

}

```

## isal.Writer / isal.NewWriterLevel / isal.CompressCopyLevel

### Example: Using isal.Writer (default compression)
```go
package main

import (
	"bytes"
	"fmt"
	"os"

	isal "github.com/zjj/ISALgo2/v2"
)

func main() {
	input := []byte("hello, isal!")
	var compressed bytes.Buffer

	w, err := isal.NewWriter(&compressed)
	if err != nil {
		panic(err)
	}
	w.Write(input)
	w.Close()

	fmt.Printf("Compressed %d bytes to %d bytes\n", len(input), compressed.Len())
}
```

### Example: Using isal.NewWriterLevel (custom compression level)
```go
package main

import (
	"bytes"
	"fmt"
	"os"

	isal "github.com/zjj/ISALgo2/v2"
)

func main() {
	input := []byte("compress with best compression!")
	var compressed bytes.Buffer

	w, err := isal.NewWriterLevel(&compressed, isal.BestCompression)
	if err != nil {
		panic(err)
	}
	w.Write(input)
	w.Close()

	fmt.Printf("Compressed %d bytes to %d bytes\n", len(input), compressed.Len())
}
```

### Example: Using isal.CompressCopyLevel (streaming, file-to-file)
```go
package main

import (
	"log"
	"os"

	isal "github.com/zjj/ISALgo2/v2"
)

func main() {
	in, err := os.Open("input.txt")
	if err != nil {
		log.Fatal(err)
	}
	defer in.Close()

	out, err := os.Create("output.txt.gz")
	if err != nil {
		log.Fatal(err)
	}
	defer out.Close()

	if err := isal.CompressCopyLevel(in, out, isal.DefaultCompression); err != nil {
		log.Fatal(err)
	}
}
```
