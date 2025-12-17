# FTimer


```lua
(method) FTimer:new(duration: number, loops: number, fractions: table)
  -> object: FTimer?
```

Fractional timer object.

@*param* `duration` — Duration of timer

@*param* `loops` — Time of loops in this timer. -1 to infinite looping

@*param* `fractions` — Table with fractions.
As index you can use float number from 0 to 1 or range (as example, ["0.8-0.9"])
As value you should use function. 
Range function has 3 arguments (timer, fraction and relative fraction)
Float function has 1 argument (timer)

# Methods
## pause


```lua
(method) FTimer:pause()
```

Pause timer

## paused


```lua
boolean
```

## remove


```lua
(method) FTimer:remove()
```

Remove timer

## start


```lua
(method) FTimer:start()
```

Starts timer

## update


```lua
function FTimer.update(self: FTimer)
```

Update function, uses internally. Don't use it in your code

## update_func


```lua
thread
```


---

# FTimer


```lua
FTimer
```


---

# FTimer.__index


```lua
FTimer
```


---

# FTimer.new


```lua
(method) FTimer:new(duration: number, loops: number, fractions: table)
  -> object: FTimer?
```


---

# FTimer.pause


```lua
(method) FTimer:pause()
```


---

# FTimer.paused


```lua
boolean
```


```lua
boolean
```


---

# FTimer.remove


```lua
(method) FTimer:remove()
```


---

# FTimer.start


```lua
(method) FTimer:start()
```


---

# FTimer.update


```lua
function FTimer.update(self: FTimer)
```
