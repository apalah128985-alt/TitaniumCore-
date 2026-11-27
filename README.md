# TitaniumCore+
by 2346k & Frenzy_

Dua proyek terpisah (satu jar per versi):
- `1.21.11/` : Java 21, Loom 1.14, Mojang mappings
- `26.3/`    : Java 25, Loom 1.17, tanpa mappings (unobfuscated)

Loader: Fabric 0.19.5. Build otomatis lewat GitHub Actions (tab Actions -> Artifacts).
Semua fitur punya toggle di `config/titaniumcore.json`.
Mixin fitur ditambahkan bertahap di `src/main/java/com/titaniumcore/mixin/`
(daftarkan di `titaniumcore.mixins.json`).
