# Maps

- [Maps](#maps)
  - [Declaring & Accessing values](#declaring--accessing-values)
  - [Keys & Values](#keys--values)
    - [Print both keys & values](#print-both-keys--values)
    - [Print only keys](#print-only-keys)
    - [Print only Values](#print-only-values)
  - [`ok` idiom](#ok-idiom)
  - [Modifying Items](#modifying-items)
    - [Updating & Adding items](#updating--adding-items)
    - [Deleting items](#deleting-items)
    - [Clear all items](#clear-all-items)
  - [References](#references)

## Declaring & Accessing values

```go
sammy := map[string]string{"name": "Sammy", "animal": "shark", "color": "blue", "location": "ocean"}
name := sammy["name"]
```

## Keys & Values

### Print both keys & values

```go
for key, value := range sammy {
  fmt.Printf("%q is the key for the value %q\n", key, value)
}
```

### Print only keys

```go
keys := []string{}

for key := range sammy {
    keys = append(keys, key)
}
fmt.Printf("%q", keys)
```

### Print only Values

```go
values := make([]string, len(sammy))

var i int

for _, v := range sammy {
    values[i] = v
    i++
}
fmt.Printf("%q", values)
```

## `ok` idiom

```go
counts := map[string]int{}
// First return will be zero value for the value type of the map
// Second return value will be a boolean indicating the key existence
count, ok := counts["sammy"]
fmt.Println(count, ok) // 0, false
```

## Modifying Items

### Updating & Adding items

```go
map[key] = value
```

### Deleting items

```go
delete(map, key)
```

### Clear all items

```go
sammy = map[string]{string}
```

## References

- <https://www.digitalocean.com/community/tutorials/understanding-maps-in-go>
