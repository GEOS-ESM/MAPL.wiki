As a module grows larger, the only way to modularize it is to break it into several modules.
This exposes the internal structure, raising the potential for unnecessary global name clashes
and giving the user of the module access to what ought to be private data and/or procedures.

In addition,  if a change is made to the code inside a module procedure,
even a private one, a recompilation of of every file which accesses the module, directly or indirectly,
is necessary.

To avoid the above issues, a separate program unit (submodule) is introduced (Fortran 2008) 
to allow a module procedure to have its interface defined in a module while its
body is provided in the submodule.

### Definition
A submodule is a program unit that extends a module or another submodule. 
It may contain the definitions of procedures declared in a module or another submodule.

Submodules can access the things declared in their parent module or submodule by host association - the source code can still access PRIVATE things in the same way that it could if it was still part of the physical source code of the parent.

A change in a submodule cannot alter an interface in the module.

The submodule feature allows the separation of:
- routine and variable declarations (Fortran interfaces), and
- routine implementations.

A submodule contains the implementations of routines. 
This can also serve as a purpose of hiding the source for the module from 
entities who have no need to know it. 
Another advantage of submodules is that they prevent compilation cascades 
in situations of complex dependencies.


The entities (variables, types, procedures) declared by the submodule are local to that submodule, 
with the sole exception of separate module procedures that are declared in the ancestor module and defined in the submodule. 


### Access to parent's entities


A submodule can access the entities from its parent module or submodule by host association. 
Unlike a module, a submodule cannot be referenced in other program units by use association. 
Entities declared in a submodule are only accessible from the submodule and its descendent submodules. 
Therefore, a submodule of a module does not `USE` the parent module.

The submodule statement that starts a submodule program unit identifies the module (and perhaps another submodule) that it extends. 

### Naming submodules
- A submodule cannot have the same name as other global entities.
- The name of a submodule can be the same as the name of another submodule if they do not have the same ancestor module.

### Compilation
A parent module can be broken into submodules to avoid compilation cascades, if relevant to the processor being used. 
Changes to a module require recompilation of that module (and its descendants), and then recompilation 
of all program units that use that module (and their descendants).
Therefore, because of the cascading effect, we will need to recompile all the descendant modules of the modified modules. 

Even if a module procedure implementation in a submodule is changed, as long as the module procedure interface declared in the ancestor module remains the same, a recompilation would not be needed for the user of the module.
One of the main advantages of using submodules is that when one submodule is changed, recompilation is only needed for the submodule and its descendant submodules.
Submodules subsequently speed up the build process in addition minimising the number of files that are affected during a change.

Submodules don’t make your code any faster (nor any slower), but they can lead to a dramatic improvement in programmer productivity through better partitioning and reduced build times.

Splitting a module into submodules can also reduce the memory requirement during compilation.

### Compilation statistics for OuterMetaComponent with submodule files

We first compile the entire MAPL. Then we `touch` the `OuterMetaComponent.F90` files and the `OuterMetaComponent` related submodules files. We measure the time it takes to recompile.

|  Compiler | `discover` | `bucy` |
| --- |  --- | --- |
| gfortran | 31.978 |   25.612 |
| nagfor | 23.324 | 17.088 |
| ifort | 34.951 | 32.370 |
| ifx| 30.525 | 30.307|



---

|  Compiler | `discover` | `bucy` |
| --- |  --- | --- |
| GNU 13.3.0 | 54.58 |   44.73 |
| GNU 14.2.0 | 55.42 | 44.42 |
| Intel 2021.13.0 |  | 43.30 |
| Intel 2024.2.0 | 44.52 | |
| NAG 7.2-7215 | 210.07 | |
| NAG 7.2.06 | | 52.77 |


### Compilation statistics for StateRegistry with submodule files

We broke the `StateRegistry` module into 28 submodules files. Here are the compilations statistics when we only compile the new `StateRegistry.F90` and the related submodule files with 8 threads.

|  Compiler | `discover` | `bucy` |
| --- |  --- | --- |
| gfortran | 13.654 | 8.354   |
| nagfor | 20.568 | 12.343 |
| ifort | 22.114 | 13.756 |
| ifx| 17.928 | 12.929 |


#### References
- [Submodules (Fortran 2008)](https://www.ibm.com/docs/en/openxl-fortran-aix/17.1.1?topic=procedures-submodules-fortran-2008), IBM Open XL Fortran for AIX.
- [SUBMODULE](https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2023-0/submodule.html), Intel
- [What are submodules and how are they used?](https://stackoverflow.com/questions/22825841/what-are-submodules-and-how-are-they-used), stackoverflow.com, April 2014.
- [We All Live in a Yellow Submodule](https://stevelionel.com/drfortran/2015/07/07/doctor-fortran-in-we-all-live-in-a-yellow-submodule/#more-192), Doctor Fortran, July 2015.
- [The new features of Fortran 2008](https://wg5-fortran.org/N1801-N1850/N1828.pdf), John Reid, May 2010.
- [Progress on Fortran 2003 and the Technical Report on Enhanced Module Facilities](https://fortran.bcs.org/2004/ukfortran04.htm), John Reid, September 2021.
- [Fortran Wiki - Submodules](https://fortranwiki.org/fortran/show/Submodules), April 2014.


