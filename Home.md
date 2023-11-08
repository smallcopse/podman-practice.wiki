Welcome to the podman-practice wiki!

## ubi8 images

### ubi8

- [image](https://catalog.redhat.com/software/containers/ubi8/ubi/5c359854d70cc534b3a3784e?architecture=amd64&image=653651266d2632908205ec42)

### ubi8-minimal

- [UBI minimal イメージの概要](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_understanding-the-ubi-minimal-images_assembly_types-of-container-images)
- [image](https://catalog.redhat.com/software/containers/ubi8/ubi-minimal/5c359a62bed8bd75a2c3fba8?architecture=amd64&image=652fd555eab15fcc8f3cfe0d)

`ubi-minimal` という名前の UBI minimal イメージは、  
縮小された事前にインストールされたコンテンツセットおよびパッケージマネージャー (`microdnf`) を提供します。  
これにより、イメージに含まれる依存関係を縮小しながら、`Containerfile` を使用できます。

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

### ubi8-micro

- [UBI マイクロイメージの概要](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_understanding-the-ubi-micro-images_assembly_types-of-container-images)
- [image](https://catalog.redhat.com/software/containers/ubi8-micro/601a84aadd19c7786c47c8ea?architecture=amd64&image=651ed37df3dac4b95d9f0d21)

`ubi-micro` は、取得可能な最小の UBI イメージで、パッケージマネージャーと、  
通常はコンテナーイメージに含まれるすべての依存関係を除外することで得られます。  
これにより、他のアプリケーションに UBI Standard、Minimal、または Init を使用する場合でも、  
`ubi-micro` イメージをベースとするコンテナーイメージに対する攻撃対象領域を最小限に抑えられるので、  
minimal アプリケーションに適しています。  
Linux ディストリビューションパッケージのないコンテナーイメージは Distroless コンテナーイメージと呼ばれます。

## Application images

- Apache httpd 2.4
  - [ubi8/httpd-24](https://catalog.redhat.com/software/containers/ubi8/httpd-24/6065b844aee24f523c207943?architecture=amd64&image=65365f7ba4d8daab7643a51b)
- Apache 2.4 with PHP 7.4
  - [ubi8/php-74](https://catalog.redhat.com/software/containers/ubi8/php-74/5f521244e05bbcd88f128b63?architecture=amd64&image=653666f51528ddff44b3a551)
- Apache 2.4 with PHP 8.0
  - [rhel8/php-80](https://catalog.redhat.com/software/containers/rhel8/php-80/61f79ff5ba9e057a1e43ca68?architecture=amd64&image=6536677aedcb1233b59bea7b&container-tabs=overview)