# construct()
The construct function of Fsm has one param,it's a array.Here is it's keys' meaning.
* init: the initial state
* events: the events collection
  * name: the event's name
  * from: the from state
  * to: the to state

```
$fsm = new Fsm([
    'init'=> 'green',
    'events'=> [
        ['name'=> 'warn', 'from'=> 'green', 'to'=> 'yellow'],
        ['name'=> 'stop', 'from'=> 'yellow', 'to'=> 'red'],
        ['name'=> 'go', 'from'=> 'red', 'to'=> 'green'],
    ]
]);
```
# on()

### bind
The `on` function bind your bussines on the exist event.And `on('warn', function(){})` = `onWarn(function(){})`
```
$fsm->onWarn(function() {
    echo 'This is warn';
});
```

### usage
After you bind event, you can call the function which has the same name as the event's name.
```
$fsm->warn();  // This is warn
```

# now()
The `now` function will return the current state.

```
$fsm->now();  // green
```

# log()
The `log` function will return the history of state transitions.
```
$fsm->warn();
$fsm->log();  // ['green', 'yellow']
```

# is()
The `can` funtion judge if the given state is the current state.
```
$fsm->is('yellow'); // true
```

# can()
The `can` funtion judge if the current state can transform to the given state.
```
$fsm->can('green'); // false
```



