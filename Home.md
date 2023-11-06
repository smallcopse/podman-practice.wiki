Welcome to the podman-practice wiki!

## ubi8 images

### ubi8

- [image](https://catalog.redhat.com/software/containers/ubi8/ubi/5c359854d70cc534b3a3784e?architecture=amd64&image=653651266d2632908205ec42)

### ubi8-minimal

- [UBI minimal イメージの概要](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_understanding-the-ubi-minimal-images_assembly_types-of-container-images)
- [image](https://catalog.redhat.com/software/containers/ubi8/ubi-minimal/5c359a62bed8bd75a2c3fba8?architecture=amd64&image=652fd555eab15fcc8f3cfe0d)

### ubi8-init

- [UBI init イメージの概要](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_understanding-the-ubi-init-images_assembly_types-of-container-images)
- [image](https://catalog.redhat.com/software/containers/ubi8/ubi-init/5c359b97d70cc534b3a378c8?architecture=amd64&image=6536594cd83531ebb463e276)

`ubi8-init` イメージは `ubi8 `イメージの上に構築されるため、その内容はほとんど同じです。ただし、重要な相違点がいくつかあります。

- `ubi8-init`:
  - CMD は `/sbin/init` に設定され、デフォルトで `systemd` Init サービスを開始します。
  - `ps` およびプロセス関連のコマンド (`procps-ng` パッケージ) が含まれます。
  - また、`SIGRTMIN+3` を `StopSignal` として設定しています。  
    これは、`ubi8-init` の `systemd` が通常の終了信号 (`SIGTERM` および `SIGKILL`) を無視しているためですが、  
    `SIGRTMIN+3` を受け取った場合は無効になります。
- `ubi8`:
  - CMD は `/bin/bash` に設定されます。
  - `ps` およびプロセス関連のコマンド (`procps-ng` パッケージ) は含まれません。
  - 通常の終了シグナルを無視しません (`SIGTERM` および `SIGKILL`)。