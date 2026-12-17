# 🌐 Instalador Web USB — AgroERP Datalogger (ESP32 & ESP32-S3)

Este instalador permite que qualquer produtor grave o firmware do **Datalogger** direto pelo navegador (**Chrome** ou **Edge**), escolhendo dinamicamente o tamanho da memória **LittleFS** sem precisar instalar Arduino IDE nem Python.

---

## 📁 Estrutura de Pastas para Publicação (GitHub Pages)

Você **não** precisa colocar seus códigos-fonte (`.ino`, `.h`) no repositório público. Basta publicar apenas o conteúdo desta pasta `WebFlasher/` — **e não precisa renomear os arquivos exportados pela Arduino IDE**:

```text
WebFlasher/
├── index.html
└── firmware/
    ├── manifest.json
    ├── esp32/
    │   ├── Datalogger_V_2_7_0.ino.bootloader.bin   (gravado em 0x1000)
    │   ├── boot_app0.bin                           (gravado em 0xE000)
    │   └── Datalogger_V_2_7_0.ino.bin              (gravado em 0x10000)
    └── esp32s3/
        ├── Datalogger_V_2_7_0.ino.bootloader.bin   (gravado em 0x0)
        ├── boot_app0.bin                           (gravado em 0xE000)
        └── Datalogger_V_2_7_0.ino.bin              (gravado em 0x10000)
```

*(Nota: Não é necessário subir `partitions.bin` — o próprio `index.html` gera o `partitions.bin` válido com MD5 em tempo real no navegador e grava em `0x8000`.)*

---

## 🛠️ Como Exportar os Binários na Arduino IDE (para cada placa)

Como **ESP32 DevKit (Xtensa LX6)** e **ESP32-S3 (Xtensa LX7)** são arquiteturas diferentes (e usam offsets de bootloader diferentes: `0x1000` vs `0x0`), é obrigatório compilar uma vez para cada modelo:

1. **ESP32 DevKit Clássico (`firmware/esp32/`):**
   * Selecione **ESP32 Dev Module** → **Sketch → Exportar Binário Compilado** (`Ctrl + Alt + S`).
   * Copie `Datalogger_V_2_7_0.ino.bootloader.bin`, `boot_app0.bin` e `Datalogger_V_2_7_0.ino.bin` de `build/esp32.esp32.esp32/` para `WebFlasher/firmware/esp32/`.
2. **ESP32-S3 (`firmware/esp32s3/`):**
   * Selecione **ESP32S3 Dev Module** → **Sketch → Exportar Binário Compilado**.
   * Copie os mesmos 3 arquivos de `build/esp32.esp32.esp32s3/` para `WebFlasher/firmware/esp32s3/`.

*(Se no futuro você mudar o nome do arquivo principal para `Datalogger_V_2_8_0.ino`, basta alterar `"sketchName"` em `firmware/manifest.json`.)*

---

## 🚀 Como Testar Localmente (Antes de Subir)

> **Importante:** A *Web Serial API* não funciona abrindo o `index.html` com duplo clique (`file://`). Use um servidor local (`localhost`):

```powershell
cd Datalogger_V_2_7_0\WebFlasher
python -m http.server 8080
```
Depois abra `http://localhost:8080` no **Google Chrome** ou **Microsoft Edge**.
