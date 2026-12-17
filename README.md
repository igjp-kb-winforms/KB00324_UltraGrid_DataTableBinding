# UltraGrid に DataTable をバインドする方法

UltraGrid に `DataTable` をバインドして表示するサンプルです。
`DataTable` に列と行を追加し、プライマリキーを設定したうえで、`DataSource` に渡しています。

詳しい解説は、KB 記事「[UltraGrid に DataTable をバインドする方法](https://kb.jp.infragistics.com/?p=324)」を参照してください。

## ポイント

- [Form1.cs](UltraGrid_DataTable_CS/Form1.cs): `getData` メソッドで `DataTable` を作り、`Form1_Load` で `ultraGrid1.DataSource` に設定しています。

## 実行方法

Visual Studio でソリューション `UltraGrid_DataTable_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 です。
Infragistics Windows Forms v19.1 のアセンブリ (`Infragistics4.*.v19.1`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
