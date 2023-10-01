the plugin system will look for a exported function to pass stuff to

this exported function and others are created by the `entry` macro

it takes your plugin struct and calls specific function for each event

`Plugin` struct definition
```rust
pub trait Plugin: Any + Sync {

    fn new(plugin_data: &PluginData) -> Self;

    fn main(&self);

    fn on_dll_load(&self, engine_data: Option<&EngineData>, dll_ptr: &DLLPointer) {}

    fn on_sqvm_created(&self, sqvm_handle: &CSquirrelVMHandle) {}

    fn on_sqvm_destroyed(&self, context: ScriptVmType) {}

    fn runframe(&self) {}
}
```

basic types and functions are provided by `rrplug::prelude`