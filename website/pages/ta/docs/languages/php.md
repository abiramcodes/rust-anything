---
title: "PHP (preview)"
description: "PHP preview-ல இருக்கு. analyze ஒரு PHP app-ஐ plan பண்ணும், மேலும் ஒரு PHP CLI அல்லது server-ஐ record பண்ணி, replay பண்ணி, Rust front door-க்கு பின்னாடி வைக்கலாம்."
---

# PHP (preview)

| | |
| --- | --- |
| Unit | functions மற்றும் `public static` methods கொண்ட ஒரு folder |
| Bridge | அடுத்து வருது: ஒரு C ABI மேல PHP FFI |
| இப்போதைக்கு | முழு apps: CLIs மற்றும் servers (`php -S`)-க்காக `app record`, `app replay` மற்றும் front door |
| நிலை | Preview: `analyze` மற்றும் முழு apps மட்டும்; units-ஐ இன்னும் bridge பண்ண முடியாது |

`analyze` ஒரு PHP app-ஐ plan பண்ணும்: Composer packages மற்றும் PSR-4 autoloading, loose comparison மற்றும் integer overflow ஆகி floats ஆகுறது போன்ற risks, மற்றும் crates-க்கு map பண்ணப்பட்ட Composer packages. Types PHP types மற்றும் phpdoc-ல இருந்து வரும்.

ஒரு PHP CLI அல்லது server-ஐ record பண்ணி, replay பண்ணி, Rust front door-க்கு பின்னாடி வைக்கலாம்:

```sh
rust-anything app record . -- php cli.php
rust-anything app record . --http -- php -S 127.0.0.1:{port} router.php
rust-anything app replay .
rust-anything app front-door .
```

PHP-யோட FFI வழியா அதோட units-ஐ Rust-க்குள்ள port பண்றது அடுத்த step ([issue #2](https://github.com/erkamyaman/rust-anything/issues/2)). அதுவரைக்கும், `bridge` தெளிவான message-ஓட PHP units-ஐ மறுத்துவிடும்.

CI PHP-ஐ install பண்ணாது, அதனால PHP tests அது உள்ள machine-ல மட்டும் தான் run ஆகும்.
