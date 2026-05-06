# VEX Macro Updates

Bu repo VEX Macro otomatik guncelleme kanali icin kullanilir.

Program manifesti buradan okur:

```text
https://raw.githubusercontent.com/melihberbr/vex/main/update.json
```

Patch ZIP dosyalari GitHub Releases bolumune asset olarak yuklenir.

Her yeni surumde:

1. `E:\vexmacro\release_output\updates\update.json` dosyasini repo ana dalina guncelle.
2. `E:\vexmacro\release_output\updates\VEXMCRO_patch_*.zip` dosyasini GitHub Release asset olarak yukle.
3. Kullanici programi acinca guncellemeyi otomatik gorur.
