_Q: The M0001 command contain the argument 'intersection'. How does this command work?_

A: The 'intersection' argument means which individual intersections the command applies to. 'intersection' contain a comma separated list e.g. "1,2,3" of all intersections. Just like the corresponding statuses which uses 'intersection', the 'status' also needs to be a comma separated list, e.g. M0001: intersection="1,2", status="True,True".

The value of intersection='0' means it applies for all intersections.

Please note that not all TLC supports any other value than intersection='0'.