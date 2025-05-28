# Introduction
Starting with MAPL v2.56.0 a new procedure is available `StateFilterItem`.

The basic idea is that the user can provide
1. An ESMF `State`
2. An ESMF `config`
3. an item name which is a field in the state.

It returns an allocatable array that has been evaluated according to a rule provided in the `config`.

# API

This is Fortran subroutine with the following API which is overloaded for 2D and 3D R4 Fields.
```
   interface StateFilterItem
      procedure StateFilter_R4_2D
      procedure StateFilter_R4_3D
   end interface

   subroutine StateFilter_R4_2D(state, config, itemName, array, rc)
      type(ESMF_State), intent(inout) :: state
      type(ESMF_Config), intent(inout) :: config
      character(len=*), intent(in) :: itemName
      real(REAL32), allocatable, intent(out) :: array(:,:)
      integer, optional, intent(out) :: rc

   subroutine StateFilter_R4_3D(state, config, itemName, array, rc)
      type(ESMF_State), intent(inout) :: state
      type(ESMF_Config), intent(inout) :: config
      character(len=*), intent(in) :: itemName
      real(REAL32), allocatable, intent(out) :: array(:,:,:)
      integer, optional, intent(out) :: rc
```

# Rules
The procedure looks inside the provided `Config` for a key/value pair for the `itemName` which the following syntax
```
FILTER.itemName: rule
```

# Using StateFilterItem with the ACG (Automatic Code Generator)