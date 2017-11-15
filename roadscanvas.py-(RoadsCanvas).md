`RoadsCanvas` is in charge of the display. It owns an instance of `RoadModel`, and it knows how to pick two random points and connect them with the road model, get the list of new lines that were created during that process, and draw them on its canvas.

`RoadsCanvas.__init__(c, text='')` makes an empty roadmodel and takes charge of a tkinter Canvas (`c`)

`RoadsCanvas.add_random_pts()` adds two random points and connects them with the road model, gets the list of new lines, and draws them on the canvas it has.

`RoadsCanvas.idlelp()` is called when the user interface is idle (and it calls `add_random_pts()`)

`RoadsCanvas.snapshot()` takes snapshot and saves it to a file (`roadnetwork-snapshot-(time).ps`)