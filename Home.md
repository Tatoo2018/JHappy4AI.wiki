## How to up to version

Eclipseプラグイン（Tycho）プロジェクトでバージョンを上げる場合、連動する以下の**9箇所**のファイルをすべて更新する必要があります。
（例：`1.0.5` から `1.0.6` へアップデートする場合）

### 🔍 実際のコミット例
各ファイルがどのように変更されるか、実際の差分（Diff）は以下のコミット履歴を参考にしてください。

* [4177155: Bump version to 1.0.6](https://github.com/Tatoo2018/JHappy4AI/commit/4177155be4deb4716b6721f3ddd5fc7d6f827956)

### 1. Maven / Tycho レイヤー (`pom.xml`)
プロジェクト全体のビルドバージョンを管理します。`SNAPSHOT` を付けます。

* **`pom.xml` (Root)**
  * `<version>1.0.6-SNAPSHOT</version>` に更新
* **`JHappy4AI-updatesite/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.6-SNAPSHOT` に更新
* **`JHappy4AI_eclipseJUnitproject/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.6-SNAPSHOT` に更新
* **`JHappy4AI_eclipsePDEproject/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.6-SNAPSHOT` に更新
* **`com.jhappy.jhappy4ai.feature/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.6-SNAPSHOT` に更新

### 2. OSGi メタデータ (`MANIFEST.MF`)
Eclipse IDEが実行時にプラグインを識別するためのバージョンです。末尾に `.qualifier` を付けます。

* **`JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF`**
  * `Bundle-Version: 1.0.6.qualifier` に更新
* **`JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF`**
  * `Bundle-Version: 1.0.6.qualifier` に更新

### 3. Feature 定義 (`feature.xml`)
複数のプラグインをパッケージ化するための定義です。末尾に `.qualifier` を付けます。

* **`com.jhappy.jhappy4ai.feature/feature.xml`**
  * `<feature>` タグの `version="1.0.6.qualifier"` に更新

### 4. 配信・更新サイト (`category.xml`)
ユーザーがインストールする際のカタログ情報です。末尾に `.qualifier` を付けます。

* **`JHappy4AI-updatesite/category.xml`**
  * `<feature>` タグの `version="1.0.6.qualifier"` に更新

---