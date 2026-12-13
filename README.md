# Home managerによるセットアップ

## Nix インストール（**要root権限**）

### macOS

NixOS communityが管理している公式の [Nix installer](https://github.com/NixOS/nix-installer) を使用する．

```bash
curl -sSfL https://channels.nixos.org/nix-latest/nix-installer | sh -s -- install --enable-flakes
```

または，[Determinate Nix](https://docs.determinate.systems/) をインストールする．
以下のページからインストーラをダウンロードするか，以下のコマンドを実行する．

```bash
curl -fsSL -o /tmp/determinate-nix.pkg \
  https://install.determinate.systems/determinate-pkg/stable/Universal
sudo installer -pkg /tmp/determinate-nix.pkg -target /
```

### Linux

[公式ページ](https://nixos.org/download/#nix-install-linux)に従ってインストール．

```bash
curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install | sh -s -- --daemon
```

Flakeを有効化．

```bash
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

## 適用

リポジトリをcloneする．

```bash
git clone https://github.com/yusekiya/home-manager.git ~/Develop/home-manager
```

### 初回

`home-manager` コマンドがないので，`nix run` から実行する．

```bash
nix run home-manager/master -- switch --flake ~/Develop/home-manager#$(whoami)@$(hostname -s)
```

ここで，セットアップ対象の項目を `flake.nix` の `homeConfigurations` に（もしなければ）事前に追加しておく．
項目の識別子は次のコマンドの出力と一致させる必要がある．

```bash
echo "$(whoami)@$(hostname -s)"
```

### 2回目以降

```bash
home-manager switch --flake ~/Develop/home-manager#"$(whoami)@$(hostname -s)"
```

## Lockファイル更新

nixpkgs と home-manager の更新

```bash
nix flake update
```

nixpkgsのみの場合

```bash
nix flake update nixpkgs
```

更新環境のビルド

```bash
nix build .#homeConfigurations."$(whoami)@$(hostname -s)".activationPackage -o result
```

新旧パッケージバージョンの比較

```bash
nix run nixpkgs#nvd -- diff ~/.local/state/nix/profiles/home-manager ./result
```

問題がなければ `flake.lock` をコミットする．その後，変更を適用．

## ロールバック

適用後に問題があれば，1つ前の世代を再アクティベートする．

```bash
"$(home-manager generations | sed -n 2p | awk '{print $NF}')/activate"
```

世代の一覧は `home-manager generations` で確認できる（先頭が現在の世代）．

適用前（ビルド時など）にエラーが出た場合は世代が作られないため，`flake.lock` などの変更を戻すだけでよい．

```bash
git restore flake.lock
```
