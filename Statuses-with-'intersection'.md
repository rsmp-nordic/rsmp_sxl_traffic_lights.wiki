_Q: S0007-S0013 and S0020 contain the return value 'intersection'. How does this argument work?_

A: 'intersection' contain the individual intersections of the TLC returned
as a comma separated list, e.g. "1,2,3". This applies to the corresponding
'status' as well, e.g. "True,True,False".

E.g. if a Traffic light controller is controlling two intersections and both of
the intersections are using fixed time control the following is returned for
S0009: intersection="1,2", status="True,True".

The TLC may also return intersection='0', where '0' simply means all
intersections of the TLC.

This principle applies for all statuses where 'intersection' is used:
S0007, S0008, S0009 S0010, S0011, S0012, S0013 and S0020.

Using comma separated lists is not a perfect solution, but it is the way it is
solved in the current version of the SXL. A better solution is would be to use
'intersection' as object type in a future version of the SXL.