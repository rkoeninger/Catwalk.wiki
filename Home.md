Welcome to the Catwalk wiki!
`map` function:

```
map : (quote list -> list)

swap                -- p q
duplicate
is-empty
quote
	empty
end-quote
quote
	duplicate
	is-pair
	quote
		duplicate   -- p p q
		left        -- l p q
		swap        -- p l q
		right       -- r l q
		swap-third  -- q l r
		duplicate   -- q q l r
		swap-third  -- l q q r
		swap        -- q l q r
		call        -- l' q r
		swap-third  -- r q l'
		swap        -- q r l'
		map         -- r' l'
		swap        -- l' r'
		pair        -- p'
	end-quote
	quote
		"must be a list"
		throw
	end-quote
	if
	call
end-quote
if
call
```

prelude definitions:
```
branch = if call
rotateDown = swap swap-third
rotateUp = swap-third swap
check-empty = duplicate is-empty
check-pair = duplicate is-pair
true = 0 0 equal
false = 0 1 equal
lesser = (not (or (equal x y) (greater x y)))
```