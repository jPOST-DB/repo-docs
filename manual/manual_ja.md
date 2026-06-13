---
title: "jPOST repository 操作マニュアル"
subtitle: "デモサイトとサンプルデータを利用した jPOST repository への投稿テスト"
author: "jPOST Project"
version: "1.0"
commit: "%%__LAST_COMMIT_ID__%%"
date: "%%__LAST_COMMIT_DATE__%%"
---

# はじめに

## jPOST repository とは

[jPOST repository](https://repository.jpostdb.org) はプロテオームの測定データを寄託・開示するための Web サイトです。
現在、プロテオーム研究の論文発表には、測定結果 (いわゆる "生データ") の開示が必要で、
データを寄託 (deposit) する公的サイト (repository) が、主にイギリスとアメリカに設けられています。
jPOST repository もそのような国際標準に沿った寄託サイトのひとつで、従来より高速なデータ転送と操作しやすい画面構成が特徴です。

![jPOST リポジトリのトップ画面](images/p02_img1.png){width=100%}

## デモサイトについて

jPOST repository では、投稿のテストや練習のためのデモサイトを開設しています。
基本的には jPOST repository と同じ画面構成・機能を備え、同じ情報の入力が必要です。
以下の URL よりアクセスできます。

<https://rep-demo.jpostdb.org/>

## サンプルデータについて

このマニュアルでは、 JPST000200 というアクセッション番号で jPOST repository に
登録されているデータセットを例に投稿の手順を説明します。
以下の URL よりこのデータセットの詳細を確認できます。

<https://repository.jpostdb.org/entry/JPST000200>

# jPOST repository にデータを投稿する

## 投稿の準備

### 利用環境を確認する

以下のバージョン以上のブラウザを使用してアクセスしてください。

- Google Chrome (最新バージョン)
- Firefox (最新バージョン)
- Microsoft Edge (最新バージョン)
- ~~Internet Explorer (Version 11)~~
- Safari (最新バージョン)

各ブラウザの最新バージョンの利用を推奨します。
最新バージョンはセキュリティとパフォーマンスの面でより優れています。

### ユーザー登録

jPOST repository にデータを投稿するにはユーザー登録が必要です。

![ログイン画面およびサインアップ画面へのリンク](images/p03_img1.png){width=100%}

※ デモサイトと本サイト (jPOST repository) の間では情報は共有されませんので、それぞれにユーザー登録が必要です。

※ デモサイトにユーザー登録済みの場合は、ページ上部メニュー → 右から2番目の「Sign in」からログインして、
次の「投稿の流れ」へ進んでください。

未登録の場合はユーザー登録を行います。

1. ページ上部メニュー → 一番右の「Sign up」をクリック。（入力画面が表示されます）

2. 以下の項目を入力します。
    - 連絡の取れるメールアドレス
    - パスワード
    - 氏名
    - 所属
    - [ORCiD ID](https://orcid.org) (任意)

3. 「Sign Up」ボタンをクリックして完了します。

![サインアップ画面](images/p04_img1.png){width=100%}

※ デモサイトでは登録確認のメールは送信されません。
本サイトでのサインアップ時には、入力されたメールアドレス宛に確認のメールが送信されます。

## 投稿の流れ

### 投稿するデータの種類

jPOST repository に登録するデータは、2 種類です。

- **生データ**: 質量分析計から出力されたデータやデータベースサーチ結果などのファイルです。
ファイルそのものを jPOST repository のサーバへ送信します。

- **メタデータ**: 「生物種」「分画方法」「消化酵素の種類」といった、主に実験手法に関わる情報です。
入力フォームからテキストを入力・選択して登録します。

### プリセットとプロジェクト

投稿手順も2つのステップに分かれています。「プリセット」と「プロジェクト」です。

- **プリセット**: メタデータを登録するセクションです。
「そのサンプルの生物種」や「分画方法」、「消化酵素の 種類」といった、実験手法に関わる情報を登録します。
この情報は jPOST repository のデータベースに記録されるので、何度も再利用することができます。

- **プロジェクト**: 生データのファイルを送信するセクションです。
投稿したいデータセットについての情報を入力し、コンピュータからファイルを送信します。
ファイルと前述のプリセット（メタデータ）の関連づけも行います。

1 つの研究結果は複数の生データファイルから構成されることもありますし、単一のファイルのこともあります。
jPOST repository で「プロジェクト」として扱っているのは、データを公開するときの一つの単位、
「分けてしまうと意味が判らなくなる最小 (以上の) 単位」です
(例えば TMT、 iTRAQといった isobaric tag の実験は、その実験セットに対応するように
測定結果ファイルを組み合わせないと、内容が理解できません)。
アクセッション番号はプロジェクト単位で発行されるため、1 本の論文に対して 1 つのプロジェクトが
作成されるケースがほとんどです。

## プリセットを登録する

プリセット登録画面に移動します。

1. ページ上部メニュー → 「Submit」をクリックします。（Submissionページへ移動します）
2. 右側の緑色の項目「Preset experimental procedure」をクリックします。

![プリセット一覧画面への移動](images/p06_img1.png){width=100%}

プリセットは以下の 4 つのカテゴリに分かれています。

- **Sample**
- **Fractionation**
- **Enzyme/Mod.**
- **MS mode**

入力順序は自由ですが、本マニュアルでは上から順に入力していきます。

### Sample

Sample プリセットを作成します。

1. Sample タブをクリックします。（初期状態で Sample タブがアクティブになっています）
2. 「Add new Sample」ボタンをクリックします。（入力フォームが開きます）

![プリセット一覧画面](images/p07_img1.png){width=100%}

3. 各入力欄の右にある例を参考に入力していきます。「[*]{.red}」のついている項目は必須です。
4. 入力が完了したら「Confirm」ボタンをクリックします。（入力内容の確認画面に移ります）

![プリセット入力画面](images/p08_img1.png){width=100%}

5. 表示内容を確認したら「Submit Sample」ボタンをクリックします。（入力画面が閉じて、いま入力したデータが一覧表に追加された状態になります）

![プリセット確認画面](images/p09_img1.png){width=100%}

![プリセット登録後のプリセット一覧画面](images/p09_img2.png){width=100%}

### Fractionation

同様の手順で Fractionation プリセットを作成します。
Fractionation カテゴリでは、「Protein」と「Peptide」は複数入力することもできます。

### Enzyme/Mod.

同様の手順で Enzyme/Mod. プリセットを作成します。

### MS mode

同様の手順で MS mode プリセットを作成します。

## プロジェクトを作成する

プロジェクト作成画面に移動します。

1. ページ上部メニュー → 「Submit」をクリックします。（Submission ページへ移動します）
2. 左側の青色の項目「Project and files」をクリックします。

### プロジェクトの種類を選択する

jPOST repository には、以下の 3 タイプのプロジェクトを登録できます。

- Mass spectrometry
- Gel electrophoresis
- Antibody

本マニュアルで取り上げるサンプルデータは Mass spectrometry のデータですので、「Mass spectrometry」をクリックします。（入力画面が開きます）

![プロジェクト一覧画面](images/p10_img1.png){width=100%}

### 入力項目

| 項目名                 | 必須/任意 | 概要                                                                                              |
|------------------------|-----------|---------------------------------------------------------------------------------------------------|
| Title                  | 必須      | 一連のデータセットのラベル。プロジェクトの一覧表に表示されます。                                  |
| Keywords               | 必須      | データセットについてのキーワードをカンマ区切りで列挙してください。                                |
| Description            | 必須      | データセットについてのより詳細な説明を記述してください。                                          |
| Parent project         |           | 選択肢にあるプロジェクトに関連したデータセットである場合、そのプロジェクトを選択してください。    |
| Announcement           | 必須      | プロジェクトをすぐに公開するか、後日に公開するか。デモサイトでは「Unfixed」のままにしてください。 |
| Principal investigator | 必須      | PI の名前。                                                                                       |
| Affiliation            | 必須      | PI の所属先。                                                                                     |
| Note                   |           | その他に明記したい情報があればここに記入してください。                                            |

1. 上記を参考に、各項目を入力します。「[*]{.red}」のついている項目は必須です。
2. 入力が完了したら「Confirm」ボタンをクリックします。（入力内容の確認画面に移ります）

![プロジェクト作成画面](images/p12_img1.png){width=100%}

3. 表示内容を確認したら「Submit Project」ボタンをクリックします。（入力画面が閉じて、入力したデータが一覧表に追加された状態になります）

![プロジェクト確認画面](images/p13_img1.png){width=100%}

4. 一覧表から作成したプロジェクトを選択します。（作成した直後であれば自動的に選択されています）

![プロジェクト登録後のプロジェクト一覧画面](images/p14_img1.png){width=100%}

## 送信するファイルを選択する

プロジェクトセクションのナビゲーションで、次の「Select files」に進みます。
この画面では、 jPOST repository へ送信するファイルをコンピュータから選択・追加します。

![アップロードファイル選択画面](images/p15_img1.png){width=100%}

ファイルは以下の 4 つのカテゴリごとに追加します。

- Raw data
- Peak list
- Search results
- Others

### Raw data

1. ファイルカテゴリのタブで「Raw data」を選択します。（初期状態では選択されています）
2. Raw data のファイルにメタデータのプリセットを関連づけるので、追加したいファイルに適したプリセットを選択します。
（選択されたプリセットが下部のパネルに表示されます）
3. 4 つのカテゴリのプリセットをそれぞれ選択していきます。

![プリセットの選択](images/p16_img1.png){width=100%}

4. プリセットの選択が終わったら、コンピュータからファイルを選択・追加します。
点線で囲まれたエリアにドラッグ＆ドロップ、または、エリアをクリックしてダイアログから選択してください。
（下部のリストにファイルが追加され、関連づけたプリセットのタイトルも表示されます）

![ファイルのドラッグ＆ドロップ](images/p17_img1.png){width=100%}

![ファイルとプリセット間の対応関係](images/p17_img2.png){width=100%}

### Peak list

1. ファイルカテゴリのタブで「Peak list」に移動します。
2. 「Format」から手元のファイルに該当するフォーマットを選びます。
3. 同様にファイルをドラッグ＆ドロップまたは選択します。

![Peak list ファイルの登録](images/p18_img1.png){width=100%}

### Search results

1. ファイルカテゴリのタブで「Search results」に移動します。
2. 「Software」から使用したソフトを選択します。
3. 「Format」から該当するフォーマットを選びます。
4. 同様にファイルをドラッグ＆ドロップまたは選択します。

![Search results ファイルの登録](images/p18_img2.png){width=100%}

### Others

Raw data、Peak list、Search results 以外にも送信したいファイルがあれば、 Others カテゴリに追加できます。

![最終的なプロジェクトへのファイルの登録結果](images/p19_img1.png){width=100%}

ファイルの追加が完了すると、上図のような状態になります。

## ファイルを送信する

プロジェクトセクションのナビゲーションで、次の「Upload files」に進みます。
先ほど追加したファイルが一覧表で確認できます。
「Upload files」ボタンをクリックすると送信が始まります。

![ファイルアップロード確認画面](images/p20_img1.png){width=100%}

日本国内からのファイル送信速度は、平均して 9 MB/sec 程度です。これは 1 GB のファイルであれば 2 〜 3 分でアップロードできる計算になります。

![ファイルアップロード画面](images/p21_img1.png){width=100%}

![ファイルアップロード完了画面](images/p21_img2.png){width=100%}

## 投稿を完了する

アップロードが完了したら、プロジェクトセクションのナビゲーションで、次の「Confirm」に進みます。

![プロジェクトの投稿要件確認画面](images/p22_img1.png){width=100%}

### 投稿の必須条件

ここまで本マニュアルどおりに進めてきた場合には、プロジェクト投稿の条件を満たしているはずですので、
緑色の文字で「All checks have passed.」と表示されています。
登録した情報に不足がある場合には、赤色の文字で「Can't submit this project.」と表示されます。
プロジェクト投稿の条件は以下です。

- Raw data のファイル
- Peak list のファイル (※ Complete submission (後述) の場合)
- Search results のファイル
- 生物種の情報 (Sample プリセットに含まれる)
- Modification の情報 (Enzyme/Mod. プリセットに含まれる)
- Instrument の情報 (MS mode プリセットに含まれる)

### 投稿タイプの選択

プロジェクトの投稿タイプを選択します。
タイプには「Partial submission」と「Complete submission」の 2 つがあります。

※ 投稿タイプは HUPO (ヒトプロテオーム機構) が定義しているものです。
詳しくは ProteomeXchange コンソーシアムのガイドライン (<http://www.proteomexchange.org/docs/guidelines_px.pdf>) を参照してください。

### ファイルの対応関係を登録する

投稿タイプで Complete submission を選択した場合は、ファイルの対応関係を登録する必要があります。
(Partial submission を選択する場合は、次の「プロジェクトをロックして投稿作業を完了する」に進んでください。)

1. 「Complete submission」を選択し、その下の「Input additional information for complete submission」をクリックします。
（対応関係を登録するウィンドウが開きます）

![ファイルの対応関係入力画面への移動](images/p23_img1.png){width=100%}

2. アップロードしたファイルがカテゴリごとに表示されるので、関連するファイルを選んで「Group selected files」ボタンをクリックします。
（下部の表にファイルグループが追加されます）

![ファイルの対応関係入力画面](images/p24_img1.png){width=100%}

3. 全てのファイルが 1 つ以上のグループに入るまで繰り返します。

4. すべて完了したら「Done」をクリックします。（ウィンドウが閉じます）

![ファイルの対応関係を入力し終わった状態の画面](images/p24_img2.png){width=100%}

### プロジェクトをロックして投稿作業を完了する

1. 画面下部の「Submit project」ボタンをクリックしてプロジェクトの投稿作業を完了します。
作業完了後は、プロジェクトの再編集はできません。（リバイズはできます）

![プロジェクトの投稿画面](images/p25_img1.png){width=100%}

2. プロジェクトセクションの最初のステップ（「Define project」）に戻りますので、プロジェクト一覧テーブルで、
該当のプロジェクトのステータスが「Submitted」になったことを確認してください。

![プロジェクト投稿完了後のプロジェクト一覧画面](images/p25_img2.png){width=100%}

投稿タイプに「Complete submission」を選択した場合は、「Submit project」ボタンをクリックした直後に、ファイルの対応関係のチェックが行われます。
ファイル数が多い場合など、チェックには数日〜一週間程度かかる場合もあります。
チェックが完了するまでの間、該当プロジェクトは「Validating」というステータスになります。

# さらに詳しい情報

## jPOST repository のデータ構造

プリセットとプロジェクト、ファイルの関係は以下のようになっています。
プリセットはユーザーごとにデータベースに記録されていますので、再利用が可能です。

![jPOST リポジトリにおけるプリセットとプロジェクトおよびファイルの関係性](images/p26_img1.png){width=100%}

## 投稿タイプ・カテゴリの選択

jPOST repository で受け付ける投稿の種類は以下のようになっています。

| 投稿タイプ | Mass spectrometry<br>(Complete submission) | Mass spectrometry<br>(Partial submission) | Gel electrophoresis | Antibody |
|------|--------|--------|--------|--------|
| 対象データ | MS データ。ただし、HPP (Human Proteome Project) 関連のデータの場合は Complete submission で投稿しなければならない。 | MS データで、Complete submission の必要条件を満たさない場合。 | 電気泳動データ（MS データを含まない）。 | 抗体データ（MS データを含まない）。 |
| 送信するファイル | 必須：Raw data, Peak list (MGF or mzML), Search results (mzTab or mzIdentML)<br>任意：Others | 必須：Raw data, Search results<br>任意：Peak list, Others | 必須：Image, Search results<br>任意：Others | 必須：Image, Search results<br>任意：Others |
| プリセット | 必須：Sample, Enzyme/Mod., MS mode<br>任意：Fractionation | 必須：Sample, Enzyme/Mod., MS mode<br>任意：Fractionation | 必須：Sample<br>任意：Fractionation | 必須：Sample<br>任意：Fractionation |

## 投稿したデータを変更する

投稿が完了したプロジェクトに対しては、以下の操作のみ可能です。再編集はできません。

- リバイズ
- 公開日の変更
- PubMed ID の登録
- Preview 用 URL の発行

いずれも、Mypage (<https://rep-demo.jpostdb.org/mypage>) より操作できます。

![Mypage 画面](images/p27_img1.png){width=100%}

## リンク集

*  jPOST repository（本サイト）
    -  <https://repository.jpostdb.org/>

*  デモサイト
    -  <https://rep-demo.jpostdb.org/>

*  動画解説 - Proteomeデータリポジトリ jPOSTrepo にデータを登録する（TogoTV）
    -  <http://togotv.dbcls.jp/20181011.html>

*  Data submission Guidelines for the ProteomeXchange Consortium
    -  <http://www.proteomexchange.org/docs/guidelines_px.pdf>

