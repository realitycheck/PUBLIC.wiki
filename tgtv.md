# 1
* CLI: https://github.com/peterbourgon/ff (**Stable**)
* TG: https://github.com/tucnak/telebot (**Trial**)
* DB: https://github.com/ent/ent (**Trial**)
* HTTP: https://github.com/labstack/echo (**Stable**)

# 2
* LOG: https://github.com/rs/zerolog (**Trial**)

# 3
* KV: https://github.com/flower-corp/rosedb (**Trial**) // kv with pattern scan + zsets
* FSM https://github.com/ryanfaerman/fsm 

```
b.fsm = fsm.Machine{
  Subject: b,
  Rules: fsm.CreateRuleset(T{"idle", "message"}, T{"message", "command"}, T{"command", "idle"})
}
b.fsmContext = FSMContext{...}