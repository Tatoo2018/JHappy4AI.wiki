## How to up to version

Eclipseプラグイン（Tycho）プロジェクトでバージョンを上げる場合、連動する以下の**9箇所**のファイルをすべて更新する必要があります。
（例：`1.0.5` から `1.0.6` へアップデートする場合）

### 🔍 実際のコミット例
各ファイルがどのように変更されるか、実際の差分（Diff）は以下のコミット履歴を参考にしてください。

* [4177155: Bump version to 1.0.6](https://github.com/Tatoo2018/JHappy4AI/commit/4177155be4deb4716b6721f3ddd5fc7d6f827956)

### 対象ファイル
プロジェクト全体のビルドバージョンを管理します。`SNAPSHOT` を付けます。

* pom.xml
* JHappy4AI-updatesite/category.xml
* JHappy4AI-updatesite/pom.xml
* JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF
* JHappy4AI_eclipseJUnitproject/pom.xml
* JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF
* JHappy4AI_eclipsePDEproject/pom.xml
* com.jhappy.jhappy4ai.feature/feature.xml
* com.jhappy.jhappy4ai.feature/pom.xml


