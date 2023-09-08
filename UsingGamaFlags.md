# Using GAMA flags

## What are flags

## Gama flags

### Available flags
 * **`enable_debug`**: Set to `true` by default, it `enable` logging the debug messages (DEBUG.OUT(...), DEBUG.ERR(...) which will follow the declaration of DEBUG.ON() on the classes). Set to false to suppress all debug logging (but regular logging using DEBUG.LOG(...) or DEBUG.TIMER(...) will still operate).
 * **`enable_logging`**: Set to `true` by default, it enables simple logging activities using DEBUG.LOG(...), DEBUG.TIMER(...). Set to `false` to prevent all logging activities (incl. debug ones) 
 * **`use_global_preference_store`**: set to `true` by default, it saves the preferences in the global (managed by the JRE) preference store. Set to `false` to save them in each GAMA instance preference store.
 * **`read_only`**: set to `false` by default, set to `true` if you want the files in the gaml editor to be read-only (impossible to modify them)

### How to use them


## Using Eclipse and SWT flags

### Available flags
### How to use them

## Using JOGL flags

### Available flags
### How to use them