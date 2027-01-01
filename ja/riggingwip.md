---
title: "セットアップ・リギング"
layout: single
---

**制作実績：** 公開不可の商業タイトルにおけるリギング／テクニカルアニメーション業務。専門的な素材を公開できない箇所は、個人制作物をデモとして掲載しています。

## 会社制作・Studio Works

### Jenny Rig (*Penknife*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>The Goblin Workshop Ltd. ・ <a href="https://store.steampowered.com/app/4464200/Penknife/">Steamページ</a> ・ (開発中、リリース時期未定)</em></p>
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_blender.gif">
      <img src="/assets/images/rigging/jenny/jenny_blender.gif" alt="Jennyリグのデモ" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;"></figcaption>
  </figure>
</div>

<!-- - **Project / Context:** *Penknife* — The Goblin Workshop Ltd -->
<p style="margin: 0 0 0.35em;"><strong>ジャンル／プラットフォーム：</strong> サバイバルホラー／PC &amp; Steam Deck</p>
<!-- - **Period / Status:** In development (release TBA) -->
<p style="margin: 0 0 0.35em;"><strong>仕様：</strong> キャラクターの本番運用に耐えるリギング、スキンウェイトペイント、エンジン内セットアップ。フェイシャルキャプチャ、モーキャプのブラッシュアップ、セカンダリモーションに対応し、今後のメンバーが有償アドオンを必要としない構成。</p>
<p style="margin: 0 0 0.35em;"><strong>役割：</strong> テクニカルアーティスト（コラボレーター）— リギング &amp; モーション</p>
<p style="margin: 0 0 0.35em;"><strong>チーム：</strong> デザイナー／プロダクトオーナー＋外部・協力メンバー</p>
<p style="margin: 0 0 0.35em;"><strong>使用ツール：</strong> Blender（Rigify, FaceIt）、Unreal Engine 5.6、Kawaii Physics、Live Link Face</p>
<p style="margin: 0 0 0.35em;"><strong>要件：</strong></p>

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 16px;">
  <ul style="flex: 1 1 280px; min-width: 0; margin: 0;">
    <li><em>キャラクターモデルのリグ＆スキニング：</em> スキンウェイトのペイントを一通り担当し、既存のスケルトンに合わせてBlenderのRigifyワークフローを適用。</li>
    <li><em>セカンダリモーション＆物理：</em> Kawaii Physicsを導入（AAA制作での経験を活用）。髪・布・付随的な揺れを担当。</li>
    <li><em>モーキャプアニメーションの調整：</em> Unreal Engine 5.6のコントロールリグを使い、エンジン内でモーションを修正。</li>
  </ul>
  <figure style="display: flex; flex: 0 1 160px; flex-direction: column; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_kawaii.gif" style="display: block;">
      <img src="/assets/images/rigging/jenny/jenny_kawaii.gif" alt="Kawaii Physicsのループ再生" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
  </figure>
</div>

**課題と対応：**

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 8px;">
  <ul style="flex: 1 1 280px; min-width: 0; margin: 0;">
    <li><em>フェイシャルセットアップの短納期対応：</em> BlenderでのARKitブレンドシェイプのワークフローと、UnrealのLive Linkを組み合わせ、短納期に対応。</li>
    <li><em>BlenderとEpicスケルトンの向きの不一致：</em> Blenderが前提とするY軸のコンストレイントを回避しつつ、有償のエクスポートアドオンを使わずに済むよう（ライセンスのない協力メンバーの作業が止まらないように）、ボーンをRigify階層へコピーしてコンストレイントを設定し、リンク／解除を自作スクリプトで自動化。</li>
  </ul>
  <figure style="display: flex; flex: 0 1 200px; flex-direction: column; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_epic_livelink.gif" style="display: block;">
      <img src="/assets/images/rigging/jenny/jenny_epic_livelink.gif" alt="フェイシャルアニメーションのループ再生" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
  </figure>
</div>
<div style="display: flex; gap: 12px; align-items: flex-start; flex-wrap: wrap; margin: 8px 0 12px;">
  <figure style="display: flex; flex: 2 1 300px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/anyrig_copiedSpine.png">
      <img src="/assets/images/rigging/jenny/anyrig_copiedSpine.png" alt="RigifyとEpicスケルトンの対応付け" style="height: 300px; width: 100%; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">X軸方向を向いたボーン（メッシュ内部の脊椎）を、直接の親子付けでRigifyの変形ボーン階層へコピー。その後、スキニング用リグ側から「回転コピー」コンストレイントを設定しています。</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 150px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/anyRig_panel.png" style="display: flex; justify-content: center;">
      <img src="/assets/images/rigging/jenny/anyRig_panel.png" alt="リンク／解除用カスタムツールのUIタブ" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">ツールUI。フィルタリング、ストレッチ無効化、全ダミーの削除をオプションとして用意しています。</figcaption>
  </figure>
</div>

---

### UE 5 モーション（*Coyote 3DCG プロモーション映像*）
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Coyote 3DCG Studio ・ <a href="https://crdg.jp/en/games/cg/coyote3d/">公式サイト</a> ・ (2024)</em></p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="margin: 0; max-width: 100%; text-align: center;">
    <a href="/assets/images/animation/CRUE/crue_finalshot.gif">
      <img src="/assets/images/animation/CRUE/crue_finalshot.gif" alt="映像アウトロのショット — 50%をUnreal Engine内でアニメーション" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center;">担当したアニメーションショット。初期のブロッキングはMayaで行いましたが、トゥイーンとブラッシュアップはすべてUnreal Engine内で完結させ、アニメーター向けの機能を検証しました。</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>ジャンル／プラットフォーム：</strong> プロモーションCG映像／Unreal Engineのショーケース</p>
<!-- - **Period / Status:** 2024 (completed) -->
<p style="margin: 0 0 0.35em;"><strong>仕様：</strong> Unreal Engineでのセカンダリモーションセットアップ＋プロモーション映像用のアニメーションショット2本。制作スタジオのUnreal Engine対応力を見込み客へ訴求する内容。</p>
<p style="margin: 0 0 0.35em;"><strong>役割：</strong> リギングサポート、R&amp;D、モーションデザイナー</p>
<p style="margin: 0 0 0.35em;"><strong>チーム：</strong> 計21名（クリエイティブ19名、制作スタッフ2名）</p>
<p style="margin: 0 0 0.35em;"><strong>使用ツール：</strong> Autodesk Maya、Unreal Engine 5.2（コントロールリグ、Kawaii Physics）</p>
<p style="margin: 0 0 0.35em;"><strong>要件：</strong></p>

- *アニメーターの負荷を下げるエンジン内セカンダリモーション：* Kawaii Physicsを組み込み、髪と布のパラメータを調整。
- *ショットごとのセカンダリモーションの方向性：* リアルタイムのKawaii Physicsをアニメーションクリップにベイクし、Unreal Engineのコントロールリグへ逆算して、アニメーターがカーブを直接編集できるようにしました。
  <div style="display: flex; justify-content: center; margin: 8px 0 16px;">
    <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
      <a href="/assets/images/animation/CRUE/crue_secondaryCollage.gif">
        <img src="/assets/images/animation/CRUE/crue_secondaryCollage.gif" alt="セカンダリモーションのサンプル集" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
      </a>
      <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">完成映像から、セカンダリモーションのサンプルを抜粋。</figcaption>
    </figure>
  </div>

**課題と対応：**

- *Unreal EngineとMayaでのアニメーション検証：* チームからはMayaでの早期チェックポイントが求められていましたが、アニメーションのトゥイーン、レビュー対応、ブラッシュアップまで、担当ショットはすべてUnreal Engine 5.2のシーケンサー内で完結させました。

{% include video id="OO69zMPYx_4" provider="youtube" %}
<p style="font-size: 0.8em; color: #aaa; margin: 4px 0 16px; text-align: center;">完成映像の短いサンプル（クレジット含む）。</p>

---

<!--
### 3D / 2D Mobile — (*Puzzle Panic!*)
![Mobile puzzle rigging clip](/assets/images/rigging/rig_mobile_puzzle.gif)
- **Details Coming Soon** 

---
-->
## 個人制作・Personal Projects

### Zeal Rig (R&D)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>個人制作・R&amp;D ・ (2024 - 継続中)</em></p>
<!-- TODO: Replace this placeholder header GIF with a better Zeal Rig hero visual. -->
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: 100%; max-width: 100%; margin: 0;">
    <!-- padding-bottom is relative to the frame width, not the GIF height. This GIF is 84.8% as tall as it is wide, so 75% shows about 88% of its height; use about 63.6% to show 75% of the GIF. -->
    <a href="/assets/images/rigging/autorigger/makerig_optim.gif" style="position: relative; display: block; width: 100%; height: 0; padding-bottom: 55%; overflow: hidden;">
      <img src="/assets/images/rigging/autorigger/makerig_optim.gif" alt="スクリプトでキャラクターリグ一式を構築するZeal Rig" style="position: absolute; top: 0; left: 0; width: 100%; height: auto; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">スクリプトのみでリグを生成。</figcaption>
  </figure>
</div>

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 12px;">
  <div style="flex: 1 1 320px; min-width: 0;">
    <p style="margin: 0;"><strong>目標：</strong> 既存のフレームワークや外部の自動リグツールを使わず、二足キャラクターのリグを一から構築する。
      <br>スキンウェイトのペイントを完了させる。
      <br>変形補助にモーフターゲットを用いる。</p>
    <p style="margin: 8px 0 0;"><strong>使用ツール：</strong> Autodesk Maya、Python</p>
  </div>
  <figure style="display: flex; flex: 0 1 280px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/autorigger/elbow_corrective.png" style="display: block;">
      <img src="/assets/images/rigging/autorigger/elbow_corrective.png" alt="補正用モーフターゲットによる肘の変形比較" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center;">例：肘の変形を改善する補正用モーフターゲット。</figcaption>
  </figure>
</div>

**課題と対応：**
- *スクリプトで再構築できるモジュール式リグ：* まず各部位を手作業で試作し、ノードグラフを文書化したうえで、スクリプト関数として再構築。骨格を最後まで組み終えてからではなく、モジュールごとに階層・命名・接続の不具合を早めに検出しました。
- *ジンバル回避：* 主要なコントロールに補助の回転コントロールを追加し、ジンバルロックを回避できるようにしました。
- *IK/FK切り替えへのアクセス：* 四肢のIK/FK属性を非表示のシェイプノードから各主要コントロールへリンクし、アニメーターが切り替えハンドルを探し回らずに済むようにしました。
- *ベンディリム：* リボン構成でツイストボーンの位置と回転を制御。
- *スペース切り替え：* 単一の基準フレームに固定せず、FK・IKの両コントロールでローカル／グローバルスペースの切り替えを実装。
- *フットロール：* 足の縁に配置したロケーターをピボットとし、回転グループを入れ子にして足の縁を中心に回転できるようにしました。

<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/spine_smaller_optim.gif">
      <img src="/assets/images/rigging/autorigger/spine_smaller_optim.gif" alt="Zeal Rigの脊椎セットアップのデモ" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">IK/FK脊椎コントロールと動作。</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/armribbons_optim.gif">
      <img src="/assets/images/rigging/autorigger/armribbons_optim.gif" alt="Zeal Rigにおけるリボン駆動の腕の変形" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">リボン駆動による腕の曲げ・ひねり変形。</figcaption>
  </figure>
</div>
<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/spaces_optim.gif">
      <img src="/assets/images/rigging/autorigger/spaces_optim.gif" alt="Zeal Rigコントロールのローカル／グローバルスペース切り替え" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">全四肢のローカル／グローバルスペースに対応（IK・FK両方）。</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/footrolls_optim.gif">
      <img src="/assets/images/rigging/autorigger/footrolls_optim.gif" alt="Zeal Rigの入れ子式フットロールピボット" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">フットロールのコントロール</figcaption>
  </figure>
</div>
---

### UE 5 ユニバーサル・バイペッド・コントロールリグ（*R&D*）
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>個人制作・R&amp;D ・ <a href="https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig">GitHubリンク</a> ・ (2024)
    <br>モデル提供：<a href="https://www.patreon.com/rafaknight/posts/shantae-3d-model-14330557">Rafaknight</a></em></p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/multirigs2.gif">
      <img src="/assets/images/rigging/ue5biped/multirigs2.gif" alt="複数キャラクターで動作するユニバーサル・バイペッド・コントロールリグ" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">同じコントロールリグ構成を複数の二足キャラクターへ適用。</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>目標：</strong> Unreal Engine 5.3のマネキン・コントロールリグを拡張し、Epicのボーン名や向きに依存せず、任意の二足スケルトンで動作するようにする。あわせて、手続き型のFKと指コントロールをカスタマイズ可能にする。</p>
<p style="margin: 0 0 0.35em;"><strong>使用ツール：</strong> Unreal Engine 5.3（コントロールリグ）、Blender</p>

**課題と対応：**
- *スケルトンの命名と向き：* ハードコードされた`CR_Mannequin`の構築処理とフォワードソルブの前提を、部位ごとのボーン変数・軸変数へ置き換え、異なるスケルトン規約にも対応できるよう設定可能にしました。
- *IK脊椎の最小ノード数制約：* カーブソルバーは4ノード以上を要求します。一時的な補助ノードで条件を満たしつつ、実際の脊椎関節は生成されたカーブへコンストレイントしています。
- *手続き型コントロール：* 指の手続き型セットアップを拡張し、コントロールの形状・色・サイズを変更可能に。同様の手法を他のFKチェーンにも適用しました。

<div style="display: flex; gap: 12px; align-items: flex-start; justify-content: center; flex-wrap: wrap; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/ue5biped_instructions.png">
      <img src="/assets/images/rigging/ue5biped/ue5biped_instructions.png" alt="キャラクターの読み込みと設定手順を示す日英併記のメモ" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">キャラクターの読み込み、ボーンの割り当て、リグ設定の手順メモ。</figcaption>
  </figure>
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/ue5biped_constants.png">
      <img src="/assets/images/rigging/ue5biped/ue5biped_constants.png" alt="ボーン配列と軸の変数を含む、腕セクションのコントロールリグ構築グラフ" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">腕のセットアップグラフ：ボーン配列と、プライマリ軸・アップ軸の設定。</figcaption>
  </figure>
</div>

<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/facial_optimized.gif">
      <img src="/assets/images/rigging/ue5biped/facial_optimized.gif" alt="UE 5コントロールリグでのフェイシャルコントロールのデモ" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">フェイシャルコントロールは、UVオフセットされた目用のヘルパーボーンを生成し、顔のボーン用コントロールを作成。ブレンドシェイプのグループオブジェクトにも対応します。</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/hairprocedural.gif">
      <img src="/assets/images/rigging/ue5biped/hairprocedural.gif" alt="UE 5コントロールリグ内で更新される手続き型コントロール" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">設定の変更に合わせて更新される手続き型コントロール。</figcaption>
  </figure>
</div>

{% include video id="j5wfEzVewhI" provider="youtube" %}
<p style="font-size: 0.8em; color: #aaa; margin: 4px 0 16px; text-align: center;">UE 5 ユニバーサル・バイペッド・コントロールリグのセットアップチュートリアル。</p>