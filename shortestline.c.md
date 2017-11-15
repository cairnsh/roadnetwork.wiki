`shortestline` is a c extension that exposes four functions:

`to_line(l1, l2)` returns the shortest line between two lines.

`to_lines(l1, list)` returns the shortest line between `l1` and a big list of lines `list`. Pretty much like this:

    shortest = None
    shortest_length = None
    for line in list:
        candidate = to_line(l1, line)
        if shortest is None or length(candidate) < shortest:
            shortest = candidate
            shortest_length = length(candidate)
    return shortest

except in C. I'm not sure if the C extension is really faster than doing this in Python now, because it probably takes a while to get all of the lines out of the Python list, but it could be faster if the list were a numpy array or something that doesn't cost very much to index.

`to_pt(p, l)` returns the shortest line between a point `p` and a line `l`

`pt_to_lines(p, list)` returns the shortest line between `p` and a big list of lines `list`

**Note: a point is a tuple of floats `(x1, y1)` and a line is `(x1, y1, x2, y2)`**