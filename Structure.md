# Structure

the plugin system will look for a exported function to pass stuff to

this exported function and others are created by the `entry` macro

it takes your plugin struct and calls specific function for each event

`Plugin` struct definition
```rust
pub trait Plugin: Any + Debug + Sync {
    fn new() -> Self;

    fn initialize(&mut self, plugin_data: &PluginData);

    fn main(&self);

    fn on_engine_load(&self, _engine: EngineLoadType) {}

    fn on_sqvm_created(&self, _sqvm_handle: &CSquirrelVMHandle) {}
    
    fn on_sqvm_destroyed(&self, _context: ScriptVmType) {}

    fn on_presence_updated(&self, _presence: &GamePresence) {}
}
```