# Variables

- [Variables](#variables)
  - [Long & Short Declarations](#long--short-declarations)
  - [Declaring various data types](#declaring-various-data-types)
  - [Zero Values](#zero-values)
  - [Short declarations are not constants](#short-declarations-are-not-constants)
  - [Go is a `Typed` Language](#go-is-a-typed-language)
  - [Multiple Assignment](#multiple-assignment)
  - [Untyped Constants](#untyped-constants)
  - [References](#references)

## Long & Short Declarations

  ```go
  var b, c int = 1, 2 // Data type of variables are written after the variable names

  var a = "hello" // If data type is not given, it will be inferred

  b, c := 1, 2 // Short declaration
  ```

## Declaring various data types

  ```go
  s := "Hello, World!" // STRING
  f := 45.06 // FLOAT
  b := 5 > 9 // BOOLEAN
  array := [4]string{"item_1", "item_2", "item_3", "item_4"} // ARRAY
  slice := []string{"one", "two", "three"} // SLICE
  m := map[string]string{"letter": "g", "number": "seven", "symbol": "&"} // MAP/OBJECT/DICTIONARY/HASH
  ```

## Zero Values

  ```go
  var a int     // 0
  var b string  // ""
  var c float64 // 0
  var d bool    // false
  // For all other types: `nil`
  ```

## Short declarations are not constants

  ```go
  i := 76
  i = 42 // They can be reassigned
  ```

## Go is a `Typed` Language

  ```go
  i := 72
  i = "Sammy" // ERROR can’t assign one type to another
  var s string
  var s string // ERROR can't redeclare
  ```

## Multiple Assignment

  ```go
  j, k, l := "shark", 2.05, 15
  ```

## Untyped Constants

  ```go
const (
    year     = 365        // untyped
    leapYear = int32(366) // int32(typed)
)

func main() {
    hours := 24                     // int(inferred)
    minutes := int32(60)            // int32(typed)
    fmt.Println(hours * year)       // 8760, int(inferred) * int(untyped)
    fmt.Println(minutes * year)     // 21900, int32(typed) * int32(untyped)
    fmt.Println(minutes * leapYear) // 21900, int32(typed) * int32(typed)
    fmt.Println(hours * leapYear)   // ERROR, int(inferred) * int32(typed)
}
```

## References

- <https://www.digitalocean.com/community/tutorials/how-to-use-variables-and-constants-in-go>
