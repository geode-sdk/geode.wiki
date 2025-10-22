Planned changes for the next major Geode update. Most of these are ABI or API breaking, which is why we have to delay them

## Changes
* Switch to using [romver](https://romversioning.github.io/romver/)?
  * This will likely only be done for Geode itself, and not for mods
* Rethink dependency importance, maybe only have `required` and `optional`.
  * Naming of the current system is confusing, perhaps recommendations should just be separate
* Switch to `std::move_only_function` (c++23 only and unavailable, [c++20 implementation](https://github.com/zhihaoy/nontype_functional))
* Use string_view and span in most cases of `std::string const&` and `std::vector<T> const&`
* Add noexcept everywhere?
* Make Layout::ignoreInvisibleChildren default to true
* remove geode::cast::as and cacao's vectorToCCArray (move it to ccarrayext or something)
* Make MDTextArea pimpl or just final