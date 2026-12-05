# Readable Code

- **Names carry the meaning.** A function says what it does, a variable says what it holds. Rename unclear names you meet in the code you touch.
- **Small units.** One function does one thing. Extract once a function grows past 20–30 lines, mixes levels of abstraction, or nests deeper than two levels.
- **Flat control flow.** Guard clauses and early returns. The happy path stays un-indented.
- **No magic.** Named constants and explicit types instead of bare literals and implicit conversions.
- **Obvious over clever.** Pick the plainest construct that works. No tricks that need a second read.
- **Fewer concepts, not fewer lines.** Readability beats line count. The example below grows from 10 to 14 lines and is better for it.

## Example

Before: nested, magic numbers, a name that says nothing.

```python
def proc(o):
    if o is not None:
        if o.items:
            t = 0
            for i in o.items:
                t += i.price * i.qty
            if t > 100:
                t = t * 0.9
            return t
    return 0
```

After: guard clause, named constants, each function does one thing.

```python
BULK_DISCOUNT_THRESHOLD = 100
BULK_DISCOUNT_RATE = 0.10

def order_total(order):
    if order is None or not order.items:
        return 0
    return apply_bulk_discount(sum_line_items(order.items))

def sum_line_items(items):
    return sum(item.price * item.qty for item in items)

def apply_bulk_discount(subtotal):
    if subtotal <= BULK_DISCOUNT_THRESHOLD:
        return subtotal
    return subtotal * (1 - BULK_DISCOUNT_RATE)
```

## See Also

- [comments.md](comments.md): fix unclear code with names and structure, not comments.
- [refactoring.md](refactoring.md): how to split and reshape code that breaks these rules.
- [reuse.md](reuse.md): match the project's existing conventions.
