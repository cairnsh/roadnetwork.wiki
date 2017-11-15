`window.py` sets up the user interface, and if you run it from the command line, it starts the program.

`window.start`: called when you push the Start button. sets `self.started` to true and disables "Start", enables "Stop" and "Snapshot"

`window.stop`: called when you push the Stop button. sets `self.started` to false and disables "Stop" and "Snapshot", enables "Start"

`window.snapshot`: called when you push the Snapshot button. takes a snapshot

`window.idle`: called frequently. if we are started, does 100 iterations of the road network