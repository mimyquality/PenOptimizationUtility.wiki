## 概要

Pen Optimization UtilityはQvPenの最適化ちょい足しを主目的としたツールです。  
具体的には、個別に用意されているペンのマテリアルを一つに共有化し、GPU Instancingを効かせる事でSetPassCallを削減します。  

## 導入手順

[README](../blob/main/README.md)

## 使い方

本パッケージは Packages > Pen Optimization Utility に展開されます。  
新規に置く場合はSamplesフォルダーに入っているPrefabをシーンに置いてください。  
シーンに既に存在するQvPenに適用する場合は、ペン本体を纏めている *Pens* オブジェクトに `Pen Optimize For Qv Pen` をAdd Componentし、追加された `Pen Optimize For Qv Pen` の [Setup] ボタンを1回押してください。  

ペンのメッシュを変更している場合は、物によって手作業での調整が必要です。  
(現状、私の技術力不足により、少々ハードル高めです)

## 更新履歴

[CHANGELOG](../blob/main/Packages/com.mimylab.penoptimizeutility/CHANGELOG.md)

## ライセンス

[LICENSE](../blob/main/Packages/com.mimylab.penoptimizeutility/LICENSE.md)