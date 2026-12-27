# Densha de GO! PS2 Patches

Unofficial widescreen and display-enhancement patches for the PlayStation 2 *Densha de GO!* series.

PlayStation 2版「電車でGO！」シリーズ向けの非公式ワイドスクリーン化・表示改善パッチ集です。

## Projects / 対応作品

| Game / 作品 | Features / 内容 | Status / 状況 |
| --- | --- | --- |
| Densha de GO! Ryojouhen / 旅情編 | 16:9 widescreen / ワイドスクリーン | v1.0 available / 配布中 |
| Densha de GO! Professional 2 (Best Edition only / ベスト版限定) | 16:9 widescreen, optional draw distance / 描画距離設定 | v1.0 available / 配布中 |
| Densha de GO! FINAL | Native 480p, 16:9 | In development / 開発中 |
| Densha de GO! 3 Tsuukinhen / 3 通勤編 | Details TBD / 詳細未定 | In development / 開発中 |
| Densha de GO! Shinkansen: Sanyou Shinkansen-hen / 新幹線 山陽新幹線編 | Details TBD / 詳細未定 | In development / 開発中 |

## Downloads / ダウンロード

Download the v1.0 patch packages from **[Releases](../../releases/tag/v1.0)**.

**[Releases](../../releases/tag/v1.0)** からv1.0のパッチをダウンロードできます。

> **Important / 重要:** Game ISOs and copyrighted game assets are **not** distributed. Only apply patches to compatible game copies you legally own. ゲーム本体・ISO・ゲーム素材は配布しません。

## Documentation / 詳細説明

- [日本語の説明を読む](README_JP.txt)
- [Read documentation in English](README_EN.txt)

Real PS2 hardware testing was performed on **SCPH-70000**. Results are not a guarantee of compatibility on every setup.

PS2実機の検証には **SCPH-70000** を使用しました。すべての環境での動作を保証するものではありません。

## Comparison and compatibility / 比較・動作環境

All comparison screenshots were captured in PCSX2 using the Software renderer.

比較画像はすべてPCSX2のソフトウェアレンダラーで撮影しました。

| Game / 作品 | Scenario / 撮影条件 |
| --- | --- |
| Ryojouhen / 旅情編 | Iyotetsu Route 5, JR Matsuyama Station → Dogo Onsen, morning, Moha 50 Series (No. 54) / 伊予鉄道5系統 JR松山駅前 → 道後温泉、朝、モハ50形54号車 |
| Professional 2 / プロフェッショナル2 | Shonan-Shinjuku Line, northbound, Yokohama 11:14 departure / 湘南新宿ライン 北行、横浜11:14発 |

The Professional 2 Max option is experimental, intended for PCSX2, and showed minor instability even in PCSX2, although it was less pronounced than on real hardware. Stable is recommended for stability, particularly on real hardware.

プロフェッショナル2のMaxはPCSX2向けの実験的な設定です。実機ほどではないもののPCSX2でも軽微な不安定さが確認されたため、安定性を優先する場合、特に実機ではStableを推奨します。

Real hardware requires a compatible environment capable of launching patched game images, such as Open PS2 Loader (OPL) launched via Free McBoot (FMCB) or another supported method.

PS2実機で使用する場合は、Free McBoot（FMCB）などを利用してOpen PS2 Loader（OPL）を起動できる環境等が必要です。

### Ryojouhen / 旅情編

| Original / パッチ未適用 (4:3) | Patched / パッチ適用 (16:9) |
| --- | --- |
| ![Ryojouhen original 4:3](screenshots/Densha%20de%20Go!%20Ryojou-hen_original.png) | ![Ryojouhen patched 16:9](screenshots/Densha%20de%20Go!%20Ryojou-hen_patch.png) |

### Professional 2 / プロフェッショナル2

| Original / パッチ未適用 (4:3) | Stable / 安定版 (16:9) |
| --- | --- |
| ![Professional 2 original 4:3](screenshots/Densha%20de%20Go!%20Professional%202_original.png) | ![Professional 2 Stable 16:9](screenshots/Densha%20de%20Go!%20Professional%202_Standard.png) |

| Extended / 描画距離拡張版 (16:9) | Max / 最大設定・PCSX2向け (16:9) |
| --- | --- |
| ![Professional 2 Extended 16:9](screenshots/Densha%20de%20Go!%20Professional%202_Extended.png) | ![Professional 2 Max 16:9](screenshots/Densha%20de%20Go!%20Professional%202_MAX.png) |

Screenshots were captured at the same locations, but the in-game times and transient HUD elements differ slightly. The filename "Standard" corresponds to the Stable patch.

撮影地点は同じですが、ゲーム内時刻と一時的なHUD表示には差があります。画像ファイル名の「Standard」はStable（安定版）に対応します。

## Important notices / 注意事項

This is an independently developed, unofficial fan project. Use at your own risk and back up your original ISO and save data. No warranty is provided; the developer accepts no responsibility for problems or losses resulting from use. Please do not contact the game developers, publishers or rightsholders about these patches. Report issues through GitHub Issues. All game copyrights, trademarks and other rights belong to their respective owners.

本パッチは個人制作の非公式ツールです。使用は自己責任で行い、元のISOやセーブデータをバックアップしてください。動作保証はなく、使用に伴う不具合や損失について開発者は責任を負いません。本パッチに関するメーカー・権利元へのお問い合わせはご遠慮ください。不具合報告はGitHub Issuesへお願いします。ゲームの著作権、商標その他の権利は各権利者に帰属します。

## Use of AI / AIの使用について

本プロジェクトでは、コード解析・パッチ開発・ドキュメント作成の補助に生成AI（ChatGPT）を使用しています。実機およびエミュレーターでの動作検証は開発者自身が行っています。

Generative AI (ChatGPT) is used to assist with code analysis, patch development, and documentation. Testing on real hardware and emulators is performed by the developer.

## Credits / クレジット

This patch includes portions of cheat codes originally published by Zarala, reproduced and modified with acknowledgment.
Please report any issues with these patches through this project's GitHub Issues, rather than contacting the original code author.

本パッチは、Zarala氏が公開したチートコードの一部を転載・改変して作成しています。
本パッチに関するお問い合わせや不具合報告は、元コードの作者ではなく、本プロジェクトのGitHub Issuesへお願いします。

Unofficial fan project. Not affiliated with the game publisher or rightsholders.
