# Changes for ZFS 2.3.5 and Python 3.13 / Cython 3 Compatibility

## Summary
Updated python3-libzfs to work with:
- ZFS 2.3.5 API changes (const qualifiers)
- Python 3.13 (removed `long` and `unicode` types)
- Cython 3.x (added `noexcept` to nogil callbacks)

## Changes Made

### 1. pxd/nvpair.pxd
- Added `const` qualifiers to match ZFS 2.3.5 API:
  - `nvpair_value_string`: `char **` → `const char **`
  - `nvpair_value_string_array`: `char ***` → `const char ***`
  - `nvlist_add_string_array`: `char * const *` → `const char * const *`
  - `nvlist_add_nvlist_array`: `nvlist_t **` → `const nvlist_t * const *`

### 2. pxd/libzfs.pxd
- Added `const` qualifier to `zpool_get_status`: `char **` → `const char **`
- Added third parameter to `zpool_add`: added `boolean_t` parameter

### 3. libzfs.pyx
- Added `noexcept` to all `nogil` callback functions (Cython 3 requirement)
- Fixed static method references: `self.__iterate` → `ZFSResource.__iterate` etc.
- Changed `long(value[-1])` → `int(value[-1])` (Python 3 compatibility)
- Added casts for `zpool_get_status` calls: `&msg_id` → `<const char **>&msg_id`
- Updated `zpool_add` call to include third boolean parameter: `zpool_add(..., True)`

### 4. nvpair.pxi
- Removed Python 2 `long` type check (commented out with `if False`)
- Changed `unicode` checks to `str` checks
- Added proper const casts to function calls:
  - `nvpair_value_string(..., &cstr)` → `nvpair_value_string(..., <const char**>&cstr)`
  - `nvpair_value_string_array(..., <char***>&carray, ...)` → `<const char***>&carray`
  - `nvlist_add_string_array(..., <char**>carray, ...)` → `<const char * const *>carray`
  - `nvlist_add_nvlist_array(..., <nvlist_t**>carray, ...)` → `<const nvlist_t * const *>carray`

## Testing
Successfully builds with:
- Python 3.13
- Cython 3.1.4
- ZFS 2.3.5
