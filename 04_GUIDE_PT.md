# [GUIA / RESOLVIDO] Como consertar Bose Sport Earbuds piscando vermelho e branco (reflash forçado 2.0.7 via USB)

> **⚠️ IMPORTANTE — LEIA PRIMEIRO:**
> **Faça isso SOMENTE APÓS substituir as baterias (ambos os fones — Varta CP1254 — E a bateria do estojo de carregamento)!**
> Se as baterias estiverem degradadas ou descarregadas, a gravação falhará ou poderá inutilizar os fones permanentemente. Certifique-se de que cada bateria CP1254 tenha ~3.7–3.8V+ e que a bateria do estojo esteja saudável.

Se seus **Bose Sport Earbuds** (`USB PID 0x402D`, codinome `revel`) continuam **piscando vermelho e branco** mesmo após a troca das baterias, e o site `btu.bose.com` redireciona para `/device/na-ota-page` ("Your product is up-to-date, Version 2.0.7"), é possível forçar a reinstalação do firmware oficial assinado `2.0.7` via USB e remover o bloqueio de erro.

---

## O que você precisa
- **Baterias trocadas (ambos os fones CP1254 + bateria do estojo)** e contatos limpos.
- PC com Windows + **cabo USB de dados** (não apenas de carregamento).
- **Bose Updater** instalado via `https://btu.bose.com`.
- **Fiddler Classic** (gratuito): `https://www.telerik.com/fiddler/fiddler-classic`

---

## Passo 1: Crie o arquivo `index.xml`

Salve o conteúdo abaixo como `index.xml` (por exemplo, `C:\bose_revel\index.xml`):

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

## Passo 2: Configure o Fiddler Classic

1. Abra o **Fiddler Classic** → **Tools → Options → HTTPS**:
   - Marque **`Capture HTTPS CONNECTs`** e **`Decrypt HTTPS traffic`**.
   - Aceite instalar o certificado raiz local do Fiddler.
2. Abra a aba **AutoResponder** à direita:
   - Marque **`Enable rules`** e **`Unmatched requests passthrough`**.
   - Clique em **`Add Rule`**:
     - Campo superior (sem `EXACT:`): `/ced/revel/index.xml`
     - Campo inferior: **`Find a file...`** → selecione o seu `index.xml`.
   - Clique em **`Save`**.

---

## Passo 3: Faça o reflash via USB

1. **Feche completamente o Bose Updater** na bandeja do sistema e abra-o novamente.
2. Conecte o estojo (com ambos os fones bem encaixados e tampa fechada) via USB.
3. Abra **`https://btu.bose.com`**.
   - Ele abrirá `btu.bose.com/device/echo1-device-page` com o botão verde **`Update Now` (Version 2.0.8)**.
4. Clique em **`Update Now`** e **NÃO desconecte por ~30–35 minutos** (~27 min de transferência + ~5 min de DFU/reinicialização). Você pode acompanhar em `%TEMP%\BoseUpdater.log`.

---

## Passo 4: "Update failed" no final significa SUCESSO!

No final, após o DFU e reinicialização, o site exibirá **"Update failed"**.
No log `%TEMP%\BoseUpdater.log` aparecerá:
`Expecting version to be 2.0.8, read 2.0.7`

Isso é **100% esperado**, pois simulamos `2.0.8` para gravar o firmware oficial `2.0.7`. O bloqueio vermelho/branco foi removido!

---

## Passo 5: Limpeza
Feche o Fiddler Classic e remova o certificado temporário em **Tools → Options → HTTPS → Actions → Reset All Certificates**.
