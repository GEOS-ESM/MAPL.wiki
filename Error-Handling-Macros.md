# Introduction
MAPL provides some error handling macros (defined via the preprocessor) that can make your Fortran code cleaner. The these are used in cases when your routine, either a routine you are creating or a routine you are calling provides an optional return code like so:
```
subroutine foo(...,rc)
integer, intent(out), optional :: rc

! if something goes wrong
if (present(rc)) then
   rc = bad_return_value
   return
end if

! and at the end
if (present(rc)) then
   rc = good_return_value
end if
```
and when calling food you would want to do something like this:
```
integer :: status

call foo(...,rc=status)
if (status /= good_return_value) then
! do something here
end
 
Note that most MAPL and all ESMF routines have optional return codes. In addition, other libraries also provide these such as MPI to name one. If you had to write code that in every place that would get tedious fast.