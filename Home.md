Welcome to the Catwalk wiki!
`map` function:

```
map : (quote list -> list)
                -- q p
swap            -- p q
duplicate       -- p p q
is pair         -- b p q
quote
	split       -- l r q
	pull third  -- q l r
	duplicate   -- q q l r
	pull third  -- l q q r
	swap        -- q l q r
	call        -- l' q r
	swap third  -- r q l'
	swap        -- q r l'
	map         -- r' l'
	swap        -- l' r'
	pair        -- p'
end quote
quote
	swap        -- q p
	drop        -- p
end quote
if
call
```

prelude definitions:
```
branch = if call
rotate-down = swap swap-third
rotate-up = swap-third swap
check-empty = duplicate is-empty
check-pair = duplicate is-pair
true = 0 0 equal
false = 0 1 equal
not = false true if
and = false if
or = true swap if
swap-top-two = pull-fourth pull-fourth
duplicate-top-two = duplicate swap-third duplicate swap-third swap
greater-or-equal = duplicate-top-two equal swap-third greater or
lesser-or-equal = greater not
lesser = greater-or-equal not
square-root = 0.5 power
square = 2 power
inverse = 1 swap divide
hypotenuse = square swap square add square-root
```