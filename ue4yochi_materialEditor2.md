独りUE4Shader研究

<h1> 唐突だが、Shader書きたい！ </h1>


### ということで、僕（オギ）は、今後UE4yochiで、UE4のshaderの研究をします。

# MaterialEditorYochi
## トピック
1. 参考資料
1. MaterialEditor入門
	1. PBR:物理ベースレンダリングの概要
	1. simpleな不透明Materialを作る
	1. 様々なMaterialを作る
	1. PostProcessMaterial

# 今回の参考資料
* [Unreal Engine 4で極めるゲーム開発:サンプルデータと動画で学ぶUE4ゲーム制作プロジェクト_第25,26章](https://www.amazon.co.jp/Unreal-Engine-4%E3%81%A7%E6%A5%B5%E3%82%81%E3%82%8B%E3%82%B2%E3%83%BC%E3%83%A0%E9%96%8B%E7%99%BA-%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E5%8B%95%E7%94%BB%E3%81%A7%E5%AD%A6%E3%81%B6UE4%E3%82%B2%E3%83%BC%E3%83%A0%E5%88%B6%E4%BD%9C%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%E5%92%8C%E4%B9%85/dp/4862462553)
* [Unreal Engine 4マテリアルデザイン入門](https://www.amazon.co.jp/dp/B01HHPWRFQ/ref=dp-kindle-redirect?_encoding=UTF8&btkr=1)

## Material学習の流れ

## MaterialEditorのPaletteの一覧(UE4.14.0)
* Atmophere
* Blends
* Color
* Constants
* Coordinates
* Cubemaps
* Custom
* Debug
* Foliage
* Font
* Functions
* Get Post Precess Setting
* Gradient
* Image Adjustment
* Landscape
* Lighting
* Material Attributes
* Material Layer Blend
* Math
* MAXScripts
* Misc
* Opacity
* Parameters
* Particles
* Procedurals
* Reflecctions
* Shading
* Speed Tree
* Texture
* Texturing
* Uncategorized
* Utils
* Vector Ops
* Vectors
* VFX
* World Postion Offset
* New Comment


|En|Ja|
|:-------------------------|:-----------|
| Atmosphere               | 雰囲気 |
| Blends                   | ブレンド |
| Color                    | 色 |
| Constants                | 定数 |
| Coordinates              | 座標 |
| Cubemaps                 | キューブマップ |
| Custom                   | カスタム |
| Debug                    | デバッグ |
| Foliage                  | 葉 |
| Font                     | フォント |
| Functions                | 機能 |
| Get Post Precess Setting | ポスト・プリセス設定を取得する |
| Gradient                 | 勾配 |
| Image Adjustment         | 画像調整 |
| Landscape                | 風景 |
| Lighting                 | 照明 |
| Material Attributes      | マテリアルアトリビュート |
| Material Layer Blend     | マテリアルレイヤブレンド |
| Math                     | 数学 |
| MAXScripts               | MAXScripts |
| Misc                     | その他 |
| Opacity                  | 不透明度 |
| Parameters               | パラメーター |
| Particles                | パーティクル |
| Procedurals              | 手続き |
| Reflecctions             | リフレクション |
| Shading                  | シェーディング |
| Speed Tree               | スピードツリー |
| Texture                  | テクスチャ |
| Texturing                | テクスチャリング |
| Uncategorized            | 未分類 |
| Utils                    | Utils |
| Vector Ops               | ベクトル操作 |
| Vectors                  | ベクトル |
| VFX                      | VFX |
| World Postion Offset     | 世界の位置オフセット |
| New Comment              | 新しいコメント |

#



# PBR:物理ベースレンダリングの概要

# simpleな不透明Materialを作る



# 様々なMaterialを作る
# PostProcessMaterial
