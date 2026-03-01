## How to up to version

Eclipseプラグイン（Tycho）プロジェクトでバージョンを上げる場合、連動する以下の**9箇所**のファイルをすべて更新する必要があります。
（例：`1.0.4` から `1.0.5` へアップデートする場合）

### 1. Maven / Tycho レイヤー (`pom.xml`)
プロジェクト全体のビルドバージョンを管理します。`SNAPSHOT` を付けます。

* **`pom.xml` (Root)**
  * `<version>1.0.5-SNAPSHOT</version>` に更新
* **`JHappy4AI-updatesite/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.5-SNAPSHOT` に更新
* **`JHappy4AI_eclipseJUnitproject/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.5-SNAPSHOT` に更新
* **`JHappy4AI_eclipsePDEproject/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.5-SNAPSHOT` に更新
* **`com.jhappy.jhappy4ai.feature/pom.xml`**
  * `<parent>` 内の `<version>` を `1.0.5-SNAPSHOT` に更新

### 2. OSGi メタデータ (`MANIFEST.MF`)
Eclipse IDEが実行時にプラグインを識別するためのバージョンです。末尾に `.qualifier` を付けます。

* **`JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF`**
  * `Bundle-Version: 1.0.5.qualifier` に更新
* **`JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF`**
  * `Bundle-Version: 1.0.5.qualifier` に更新

### 3. Feature 定義 (`feature.xml`)
複数のプラグインをパッケージ化するための定義です。末尾に `.qualifier` を付けます。

* **`com.jhappy.jhappy4ai.feature/feature.xml`**
  * `<feature>` タグの `version="1.0.5.qualifier"` に更新

### 4. 配信・更新サイト (`category.xml`)
ユーザーがインストールする際のカタログ情報です。末尾に `.qualifier` を付けます。

* **`JHappy4AI-updatesite/category.xml`**
  * `<feature>` タグの `version="1.0.5.qualifier"` に更新

---

### 💡 Tips: `.qualifier` について
Eclipse固有のファイル (`MANIFEST.MF`, `feature.xml`, `category.xml`) では、バージョンの末尾に必ず **`.qualifier`** を付けてください。ビルド時に Tycho がこれをタイムスタンプ（例: `1.0.5.202603011300`）に自動置換するため、Eclipse が「新しいビルド」であることを正しく認識できるようになります。