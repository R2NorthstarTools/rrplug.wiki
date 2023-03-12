# Convars

concommands are console commands. yes.

registering a concommand
```rust
// inside Plugin impl
fn on_engine_load(&self, engine: EngineLoadType) {
    let engine = match engine {
        EngineLoadType::Engine(engine) => engine,
        _ => return;
    };

    engine.register_concommand("boom", explode, "displays a explosion in the console", 0); // register the concommand
}
```

concommand use callback
```rust
#[rrplug::concommand]
fn explode(_command: CCommandResult) {
    log::info!("explode");

    const BOOM: &str = r#"
          _ ._  _ , _ ._
          (_ ' ( `  )_  .__)
      ( (  (    )   `)  ) _)
      (__ (_   (_ . _) _) ,__)
          `~~`\ ' . /`~~`
              ;   ;
              /   \
_____________/_ __ \_____________
    "#;

    for line in BOOM.split('\n') {
        log::info!("{line}")
    }
}
```