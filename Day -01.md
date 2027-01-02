# Day 01 - Getting Started with Go

## Topics Learned
- Installing Go and VS Code
- Setting up the Go extension
- Writing and running my first Go program

## Steps I Did
1. Downloaded Go grom https://go.dev/dl
2. Opened Command Prompt and ran go version to confirm the installation.
3. Installed VS Code from https://code.visualstudio.com/download.
4. Installed the Go extension from the Extensions tab, restarted VS Code, and installed the analysis tools.
5. Created a folder named "Go learning" on the Desktop and opened it in VS Code.
6. Created a file named main.go.
7. Wrote the Hello World program.
8. Ran go mod init hello in the VS Code terminal.
9. Ran go build to create hello.exe.
10. Ran .\hello.exe and saw "Hello World" printed.

## Code
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello World")
}
