# 🧰 Opções principais para baixar fotos do iPhone no Arch Linux

## 🔹 1. Usando ifuse (via libimobiledevice + usbmuxd)

Essa é a forma mais direta: montar o sistema de arquivos do iPhone e copiar as fotos.

Passo a passo

### 1- Instale os pacotes necessários:

```bash
sudo pacman -S ifuse libimobiledevice usbmuxd gvfs-afc gvfs
```

### 2- Conecte o iPhone via cabo USB.

Se for a primeira vez, o iPhone perguntará se você confia neste computador → toque em “Confiar” e digite o código.

### 3- Verifique se o dispositivo foi reconhecido:
```bash
idevicepair pair
ideviceinfo
```

Se o comando `ideviceinfo` mostrar informações do seu iPhone, ele foi detectado corretamente.

### 4- Monte o iPhone em uma pasta local:

```bash
mkdir -p ~/iphone
ifuse ~/iphone
```

### 5- Acesse suas fotos:
Elas ficam geralmente em:

```bash
~/iphone/DCIM/
```

ou

```bash
~/iphone/PhotoData/
```

Você pode copiar para seu computador normalmente:

```bash
cp -r ~/iphone/DCIM ~/Fotos_iPhone
```

### 6-Desmonte ao terminar:

```bash
fusermount -u ~/iphone
```