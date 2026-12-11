# 08 · Functions & Modules — Cheat Sheet

## Functions
```python
def area(w, h):
    """Return the area."""
    return w * h

area(3, 4)                    # positional
area(w=3, h=4)                # keyword

def greet(name, greeting="Hello"):   # default param
    return f"{greeting}, {name}!"

# No return -> returns None
```

## Scope
```python
# variables assigned in a function are LOCAL
# use `global x` to modify a module-level variable (sparingly)
```

## Flexible args, lambdas, modules
```python
def total(*args): return sum(args)        # any # of positionals
def opts(**kwargs): return kwargs          # any # of keywords

double = lambda x: x * 2
sorted(people, key=lambda p: p[1])

# reuse code:  import mymodule  then  mymodule.func()
if __name__ == "__main__":
    main()        # runs only when file is executed directly
```
