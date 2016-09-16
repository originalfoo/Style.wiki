> Provides CSS-like array parsing, whereby symmetrical values can be reduced to a shortform notation [v0.0.1+](https://github.com/aubergine10/Style/releases/tag/v0.0.1)  
>  
> See [Types](Types) for details of which properties provide shortform options.
>  
> # DEPRECATED in v0.0.7  
> This feature is deprecated from v0.0.7 onwards, and will be removed prior to v1.0.0 release. Use [`style.expand`](style.expand) instead

## What it does

The array parser is an internal function which enables array-like properties to be specified in short-form.

## How it works

An array property can have up to 4 elements, for example the [`<Padding>`](Types#padding) type specifies top, right, bottom and left padding:

```lua
style.label 'asymmetric-padding' {
  padding = {1,2,3,4}
}
```

That will have padding values of:

* Top = 1
* Right = 2
* Bottom = 3
* Left = 4

In many cases, however, your arrays are likely to be symmetrical...

### Axial symmetry

If the array is horizontally and vertically symmetrical, you only need to provide two values:

```lua
style.label 'axially-symmetric-padding' {
  padding = {5,6} -- equivalent to: {5,6,5,6}
}
```

When you provide two values, the third value defaults to the first, and the fourth value defaults to the second.

### Full symmetry

If all values are the same, you only need to provide a single value:

```lua
style.label 'fully-symmetric-padding' {
  padding = 7 -- equivalent to: {7,7,7,7}
}
```