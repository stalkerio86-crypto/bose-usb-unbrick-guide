# [GUÍA / SOLUCIONADO] Cómo reparar Bose Sport Earbuds parpadeando rojo y blanco (reflash forzado 2.0.7 por USB)

> **⚠️ IMPORTANTE — LEE PRIMERO:**
> **¡Haz esto SOLO DESPUÉS de reemplazar las baterías (ambos auriculares — Varta CP1254 — Y la batería del estuche de carga)!**
> Si las baterías están agotadas o degradadas, el flasheo fallará o puede dañar los auriculares permanentemente. Asegúrate de que cada celda CP1254 tenga ~3.7–3.8V+ y que la batería del estuche esté en buen estado.

Si tus **Bose Sport Earbuds** (`USB PID 0x402D`, nombre en clave `revel`) siguen **parpadeando en rojo y blanco** incluso después de cambiar las baterías, y `btu.bose.com` te redirige a `/device/na-ota-page` ("Your product is up-to-date, Version 2.0.7"), puedes forzar la reinstalación del firmware oficial firmado `2.0.7` por USB y quitar el bloqueo de error.

---

## Qué necesitas
- **Baterías reemplazadas (ambos auriculares CP1254 + batería del estuche)** y contactos limpios.
- PC con Windows + **cable USB de datos** (no solo de carga).
- **Bose Updater** instalado desde `https://btu.bose.com`.
- **Fiddler Classic** (gratis): `https://www.telerik.com/fiddler/fiddler-classic`

---

## Paso 1: Crea el archivo `index.xml`

Guarda este archivo como `index.xml` (por ejemplo, `C:\bose_revel\index.xml`):

```xml
<INDEX REVISION="01.00.00">
    <DEVICE ID="0x402D" PRODUCTNAME="Earbuds 500" USE_CLOUD="0">
        <HARDWARE REVISION="01.00.00">
            <RELEASE HTTPHOST="downloads.bose.com" LANGUAGES="en-us,es-mx,de,it,fr,zh-cn,nl,ja,pt-br,ru,pl" REVISION="2.0.8-fb87694" URLPATH="/ced/bose_music_china/revel/">
                <IMAGE CRC="0x3A15D305" FILENAME="revel_2x1_rom_spin_encrypted_prod_2.0.7-fb87694.bin" LENGTH="6144812" NOFORCE="0" REVISION="2.0.8-fb87694" SUBID="0"/>
            </RELEASE>
        </HARDWARE>
    </DEVICE>
</INDEX>
```

---

## Paso 2: Configura Fiddler Classic

1. Abre **Fiddler Classic** → **Tools → Options → HTTPS**:
   - Marca **`Capture HTTPS CONNECTs`** y **`Decrypt HTTPS traffic`**.
   - Acepta instalar el certificado raíz local de Fiddler.
2. Ve a la pestaña **AutoResponder** a la derecha:
   - Marca **`Enable rules`** y **`Unmatched requests passthrough`**.
   - Haz clic en **`Add Rule`**:
     - Campo superior (sin `EXACT:`): `/ced/revel/index.xml`
     - Campo inferior: **`Find a file...`** → selecciona tu `index.xml`.
   - Haz clic en **`Save`**.

---

## Paso 3: Flashea por USB

1. **Cierra completamente Bose Updater** desde la bandeja del sistema y ábrelo de nuevo.
2. Conecta el estuche (con ambos auriculares bien colocados y la tapa cerrada) por USB.
3. Abre **`https://btu.bose.com`**.
   - Se abrirá `btu.bose.com/device/echo1-device-page` con el botón verde **`Update Now` (Version 2.0.8)**.
4. Haz clic en **`Update Now`** y **NO desconectes nada durante ~30–35 minutos** (~27 min de transferencia + ~5 min de DFU/reinicio). Puedes ver el progreso en `%TEMP%\BoseUpdater.log`.

---

## Paso 4: "Update failed" al final significa ¡ÉXITO!

Al final, después de completarse el DFU y el reinicio, verás **"Update failed"**.
En `%TEMP%\BoseUpdater.log` aparecerá:
`Expecting version to be 2.0.8, read 2.0.7`

Esto es **100% normal** porque simulamos `2.0.8` para flashear el firmware oficial firmado `2.0.7`. ¡El bloqueo rojo/blanco ya se ha eliminado!

---

## Paso 5: Limpieza
Cierra Fiddler Classic y elimina su certificado temporal en **Tools → Options → HTTPS → Actions → Reset All Certificates**.
