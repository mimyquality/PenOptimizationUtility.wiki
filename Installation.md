# 導入手順

## リポジトリーのインポート

VCC(VRChat Creator Companion)または[ALCOM](https://vrc-get.anatawa12.com/ja/alcom/)をインストール済みの場合、以下の**どちらか一つ**の手順を行うことでMimyLabのリポジトリーをインポートできます。  
(ALCOMの場合、適宜読み替えてください。)  

> [!NOTE]
> 既にインポートしている場合はこの手順をスキップできます。[VPMパッケージのインポート](#vpmパッケージのインポート)へ進んでください。

- <https://vpm.mimylab.com/> へアクセスし、「Add to VCC」から`https://vpm.mimylab.com/index.json`を追加
- VCCのウィンドウで`Setting - Packages - Add Repository`の順に開き、`https://vpm.mimylab.com/index.json`を追加

![Add Repository](https://github.com/mimyquality/PenOptimizationUtility/assets/86596687/ec4dcd23-04f5-4f70-a0b7-edb6199329b1)  

[VPM CLI](https://vcc.docs.vrchat.com/vpm/cli/)を使用してインポートする場合、コマンドラインを開き以下のコマンドを入力してください。

```text
vpm add repo https://vpm.mimylab.com/index.json
```

## VPMパッケージのインポート

VCCから任意のプロジェクトを選択し、「Manage Project」からManage Packages画面に移動します。  
読み込んだパッケージが一覧に出てくるので、 **Pen Optimization Utility** の右にある「＋」ボタンを押すか「Installed Version」から直接バージョンを選ぶことで、プロジェクトにインポートします。  

リポジトリーを使わずに導入したい場合は、[Release](https://github.com/mimyquality/PenOptimizationUtility/releases)からunitypackageファイルをダウンロードして、プロジェクトにインポートしてください。  
