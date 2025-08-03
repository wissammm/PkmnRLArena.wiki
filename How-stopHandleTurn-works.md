# How stopHandleTurn works

stopHandleTurn allows you to tell the emulator to stop at a specific part of the code. It works similarly to a breakpoint but this system is much lighter and avoids verbose and slow communication between a debugger and code. When the emulator stops, you can directly read and write to memory. In our case, this is perfect for stopping when one of the agents reaches a specific state.

## How to Use It 
### Declaration
In your code, simply declare a global variable with a value of 0. I recommend declaring it as volatile to avoid compiler optimizations that might assume this variable is unused:
```c
volatile u16 stopHandleTurnDummy = 0;
```
Once created, place it in the code where you want the emulator to stop, for example:
```c
volatile u16 age = 0;
volatile u16 stopHandleTurnDummy = 0;

void dummy_function(){
    age = get_age();
    stopHandleTurnDummy = 1;
}
```
Now you just need to tell the emulator to stop when `stopHandleTurnDummy` reaches 1 (note: by convention in this project, we set this value to 1).

### Getting the Variable Address
To retrieve an address from a variable name, you can use a file generated during project compilation - a map file (usually found in the same folder as the .elf binary). One feature of this project is to parse this .map file and return the function address using the `MapAnalyzer` object:
```python
parser = data.parser.MapAnalyzer(map_path)
address_stop_dummy = int(parser.get_address('stopHandleTurnDummy'), 16)
# don't forget to convert the address to int
```
### Setting the Address 
With your gba object:
```python 
self.gba = rustboyadvance_py.RustGba()
self.gba.load(bios_path, rom_path)
```
To tell it to stop at `stopHandleTurnDummy`, you need the variable name, its memory address, a unique identifier, a stop value (1 by convention), and whether the stop is active:
```python 
is_active = True 
stop_value = 1
address_stop_dummy = int(parser.get_address('stopHandleTurnDummy'), 16)
addr_id = 33
gba.add_stop_addr(address_stop_dummy, stop_value, is_active, 'stopHandleTurnDummy', addr_id)
```
## What Can You Do With It?
Your `gba` object has access to the `run_to_next_stop(steps)` function. This function runs the emulator for a defined number of CPU steps. A large value is recommended to avoid ping-ponging between the Rust emulator and Python code (2 million because I like this number).
If `stopHandleTurnDummy` becomes 1, `run_to_next_stop(steps)` returns the ID of our previously defined stop (33 in our case). If we reach 2,000,000 steps without `stopHandleTurnDummy` becoming 1, the function returns -1.
To advance the code until `stopHandleTurnDummy`:
```python 
steps = 2000000
id = gba.run_to_next_stop(steps)
while True:  # infinite loop
    if id == addr_id:  # our stop addr id, 33
        # Do things
        break 
    id = gba.run_to_next_stop(steps)
```
The problem is that once the variable is set to 1 in the code, every time you call `run_to_next_stop`, it will automatically stop on the first CPU cycle. Before relaunching `run_to_next_stop`, you must reset the variable to 0 (or a value different from 1):
```python
id = gba.run_to_next_stop(steps)
while True:  # infinite loop
    if id == addr_id:  # our stop addr id
        # Do things
        gba.write_u16(address_stop_dummy, 0)
        break
    id = gba.run_to_next_stop(steps)
```
Instead of "do things", you can examine what's in the age variable, for example:
```python
age_addr = int(parser.get_address('age'), 16)
id = gba.run_to_next_stop(steps)
while True:  # infinite loop
    if id == addr_id:  # our stop addr id
        age_read = gba.read_u16(age_addr)
        print(f"variable age at address {age_addr} equals {age_read}")
        gba.write_u16(address_stop_dummy, 0)
        break
    id = gba.run_to_next_stop(steps)
```

