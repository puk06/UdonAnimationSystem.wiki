# Udon Animation System - Available Methods

---

## アニメーション遷移タイプ

| 種類 | 説明 |
|------|------|
| **Linear** | 一定の速度で変化します。 |
| **EaseIn** | 最初はゆっくり、終わりに向かって加速します。 |
| **EaseOut** | 最初は速く、終わりに向かって減速します。 |
| **EaseInOut** | 最初はゆっくり始まり、中間で加速し、終わりに向かって減速します。 |

---

## 注意事項

> **色が関係するアニメーション**は以下のコンポーネントのみ対応しています。  
> `Text`, `Button`, `Image`, `RawImage`, `TMP_Text`  
> （Alpha値の操作も含まれます）

---

## 補足

> `Vector3`、`Color`を渡す場面で、元の値から変えたくない部分は、そこの値を`float.PositiveInfinity`にすることで変更しないように出来ます。
> このプロジェクトでは、intだと`-1`、floatだと`float.possibleInfinity`が無効な値として表現されます。
> Colorの場合は`ColorUtils.GetInvalidColor()`、Vector3の場合は`Vector3.positiveInfinity`で無効な値を得ることが出来ます。

---

## 表示・非表示アニメーション

| 関数 | 説明 |
|------|------|
| **`Show(Element)`** | Alpha値を上げて徐々に表示します。 |
| **`Hide(Element)`** | Alpha値を下げて徐々に非表示にします。 |
| **`Fade(Element, Duration, After, FadeType, TransitionType)`** | `FadeType.In` でフェードイン、`FadeType.Out` でフェードアウトします。 |

---

## 移動アニメーション

| 関数 | 説明 |
|------|------|
| **`Move(Element, Duration, After, Pixels, MoveDirection, TransitionType, UseDefinedPosition = true)`** | 渡された方向の逆方向にずらした状態から元の場所に戻ります。 |
| **`MoveTo(Element, Duration, After, Pixels, MoveDirection, TransitionType, UseDefinedPosition = true)`** | 元の場所から指定方向にピクセル分移動します。 |
| **`MoveLocation(Element, Duration, After, AnimationDirection, TargetPosition, TransitionType, UseDefinedPosition = true)`** | `To`: 元の場所 → TargetPosition<br>`From`: TargetPosition → 元の場所 |
| **`MoveFromTo(Element, Duration, After, StartPosition, TargetPosition, TransitionType)`** | StartPosition → TargetPosition に移動します。 |

---

## 回転アニメーション

| 関数 | 説明 |
|------|------|
| **`Rotate(Element, Duration, After, AnimationDirection, TargetRotation, TransitionType, UseDefinedRotation = true)`** | `To`: 元のRotation → TargetRotation<br>`From`: TargetRotation → 元のRotation |
| **`RotateFromTo(Element, Duration, After, StartRotation, TargetRotation, TransitionType)`** | StartRotation → TargetRotation に回転します。 |
| **`Flip(Element, Duration, After, RotationAxis, TransitionType, UseDefinedPosition = true)`** | 指定された軸で180度回転します。 |

---

## スケールアニメーション

| 関数 | 説明 |
|------|------|
| **`Scale(Element, Duration, After, AnimationDirection, TargetScale, TransitionType, UseDefinedScale = true)`** | `To`: 元のスケール → TargetScale<br>`From`: TargetScale → 元のスケール |
| **`ScaleFromTo(Element, Duration, After, StartScale, TargetScale, TransitionType)`** | StartScale → TargetScale に変化します。 |

---

## 保存・定義関連

> **アニメーション開始直後の位置をオブジェクトの開始位置とする仕様**のため、  
> 再生中にもう一度再生すると開始位置がアニメーション途中のものになり、位置がずれることがあります。  
> 以下の関数で位置や色を保存・定義することで防止できます。

| 関数 | 説明 |
|------|------|
| **`SaveTransform(Element, TransformType[])`** | 指定TransformTypeの現在値を取得・保存します。 |
| **`SaveColor(Element)`** | 現在の色を保存します。 |
| **`DefineTransform(Element, Transform, TransformType)`** | 指定Transformを定義情報として登録します。 |
| **`DefineColor(Element, Color)`** | 指定Colorを定義情報として登録します。 |
| **`RemoveDefine(Element)`** | 登録された定義情報を削除します。 |
| **`ResetTransform(Element, TransformType[])`** | 定義情報をもとにTransformを復元します。 |
| **`ResetColor(Element)`** | 定義された色を復元します。 |
| **`IsRegisteredInDefineDatabase(Element)`** | Elementが定義データベース上に存在するかどうかを取得することが出来ます。|

---

## システム管理

| 関数 | 説明 |
|------|------|
| **`Cancel(Element)`** | 指定Elementのアニメーションをすべてキャンセルします。 |
| **`CancelAll()`** | 全アニメーションを即座に停止します。<br>他のスクリプトやアニメーションの動作にも影響する可能性があります。 |
| **`Exit(after)`** | 指定した秒数後にこのコンポーネントを無効化します。<br>すぐに無効化したい場合は `ExitImmediate()` を使用します。 |
| **`CancelExit()`** | 現在スケジュールされている `Exit()` の無効化処理を1回だけ取り消します。<br>`Exit()` の呼び出しごとに、一度だけキャンセルが可能です。 |
| **`ExitImmediate()`** | このコンポーネントを即座に無効化します。<br>他のスクリプトやアニメーションの動作にも影響する可能性があります。 |

---

## 便利関数など

| 関数 | 説明 |
|------|------|
| **`ColorUtils.ClampColor(r, g, b, a)`** | 0-255の値からColorを生成することが可能です。<br>`float.possibleInfinity`を使うことで変更しない値を作ることが可能です。 |

## 推奨の使い分け例

| 目的 | 推奨関数 |
|------|-----------|
| フェードイン・アウト | `Fade()` |
| 一方向の移動 | `MoveTo()` |
| 元に戻る移動 | `Move()` |
| スライドイン演出 | `MoveLocation()` |
| 拡大・縮小 | `Scale()` |
| 回転演出 | `Rotate()` または `Flip()` |

---

## 補足

- **After** はアニメーションを再生するまでの時間（秒）です。  
- **Duration** はアニメーションの再生時間（秒）です。  
- **TransitionType** により動きの滑らかさを制御できます。

## サンプルコード

```CSharp
using net.puk06.UdonAnimation;
using net.puk06.UdonAnimation.Models;
using net.puk06.UdonAnimation.Utils;
using UdonSharp;
using UnityEngine;
using UnityEngine.UI;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class UdonAnimationTest : UdonSharpBehaviour
{
    [SerializeField]
    private UdonAnimationSystem udonAnimationsystem;

    [SerializeField]
    private Text text;

    [SerializeField]
    private Text textForPosition;

    [SerializeField]
    private Text text2;

    [SerializeField]
    private RawImage rawImage;

    void Start()
    {
        if (!udonAnimationsystem.Initialized) udonAnimationsystem.Initialize();
        PlayAnimation();
    }

    private void PlayAnimation()
    {
        var targetTextLocation = RectTransformUtils.GetPosition(textForPosition);

        udonAnimationsystem
            .Hide(rawImage) // 非表示
            .Hide(text) // 非表示
            .Hide(text2) // 非表示
            .Fade(rawImage, 1.2f, 0f, FadeType.In, TransitionType.EaseOut) // 棒を1.2秒かけてEaseOutで表示
            .Move(rawImage, 2f, 0f, 800f, MoveDirection.Right, TransitionType.EaseInOut) // 棒を2秒かけてEaseInOutで左から表示
            .Move(text, 1.5f, 2.3f, 100f, MoveDirection.Right, TransitionType.EaseInOut) // テキストを2.3秒後に1.5秒かけてEaseInOutで左から表示
            .Fade(text, 1.2f, 2.5f, FadeType.In, TransitionType.EaseOut) // テキストを2.5秒後に1.2秒かけてEaseInOutで左から表示
            .MovePosition(text, 1.2f, 5f, AnimationDirection.To, targetTextLocation, TransitionType.EaseOut) // テキストを5秒後に1.2秒かけてEaseOutで渡された場所まで移動
            .Scale(text, 1.2f, 5f, AnimationDirection.To, new Vector3(0.8f, 0.8f, 0.8f), TransitionType.EaseOut) // テキストを5秒後に1.2秒かけてEaseOutで渡されたスケールに縮小
            .Fade(text2, 1f, 6.1f, FadeType.In, TransitionType.EaseOut) // 6.1秒後に1秒かけてテキスト2をEaseOutで表示
            .Fade(text, 0.3f, 10f, FadeType.Out, TransitionType.EaseIn) // 8.5秒後に2秒かけてテキストをEaseOutで非表示
            .Fade(text2, 0.3f, 10f, FadeType.Out, TransitionType.EaseIn) // 8.5秒後に2秒かけてテキスト2をEaseOutで非表示
            .Fade(rawImage, 0.3f, 10f, FadeType.Out, TransitionType.EaseIn) // 8.5秒後に2秒かけて棒をEaseOutで非表示
            .MoveTo(new Component[] { rawImage, text, text2 }, 1f, 10f, 1000f, MoveDirection.Up, TransitionType.EaseIn); // 8.5秒後に2秒かけて棒をEaseOutで非表示
    }
}
```
