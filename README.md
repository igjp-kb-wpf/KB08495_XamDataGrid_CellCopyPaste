# XamDataGrid – セルの値を別のセルにコピー＆ペーストできるようにする方法

XamDataGrid で、セルの値をコピーして別のセルに貼り付けられるようにするサンプルです。
`CellClickAction` でセルクリック時にセルを選択し、`SelectionTypeCell` でセル選択の種類を指定し、`AllowClipboardOperations` でコピーと貼り付けを有効にします。

詳しい解説は、KB 記事「[XamDataGrid – セルの値を別のセルにコピー＆ペーストできるようにする方法](https://kb.jp.infragistics.com/?p=8495)」を参照してください。

## ポイント

- [MainWindow.xaml](KB8495_SampleApp1/MainWindow.xaml): `FieldSettings` の `CellClickAction="SelectCell"` と、`FieldLayoutSettings` の `SelectionTypeCell="Extended"`、`AllowClipboardOperations="Copy,Paste"` を指定しています。
- [MainWindowViewModel.cs](KB8495_SampleApp1/MainWindowViewModel.cs): グリッドにバインドするサンプルデータ (`People`) を用意しています。

## 実行方法

Visual Studio でソリューション `KB8495_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DataGrids` 21.2.39 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。`dotnet build` でのビルドを確認しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
