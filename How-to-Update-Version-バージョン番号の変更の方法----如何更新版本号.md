##　How to Update Version / バージョン番号の変更の方法 /  如何更新版本号

---


### 🇺🇸 English

When upgrading the version in an Eclipse plugin (Tycho) project, you must update all **9** of the following linked files.
(e.g., when updating from `1.0.5` to `1.0.6`)

#### 🔍 Actual Commit Example
For a practical example of how each file is modified, please refer to the diff in the following commit history:
* [4177155: Bump version to 1.0.6](https://github.com/Tatoo2018/JHappy4AI/commit/4177155be4deb4716b6721f3ddd5fc7d6f827956)

#### 📄 Target Files
These files manage the build version for the entire project. (Append `SNAPSHOT` for Maven POMs, and `.qualifier` for Eclipse metadata files.)
* `pom.xml`
* `JHappy4AI-updatesite/category.xml`
* `JHappy4AI-updatesite/pom.xml`
* `JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipseJUnitproject/pom.xml`
* `JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipsePDEproject/pom.xml`
* `com.jhappy.jhappy4ai.feature/feature.xml`
* `com.jhappy.jhappy4ai.feature/pom.xml`

#### ⚠️ Note
After changing the version number, Eclipse might show error markers on `MANIFEST.MF` or `pom.xml`. This is not a problem.
The errors will disappear after cleaning the project, restarting Eclipse, or running an actual build.
This likely happens because the parent `pom.xml` is located outside the Eclipse workspace. Therefore, Eclipse cannot immediately react to its version change, resulting in a parent version mismatch error.

![errorimage1](https://github.com/user-attachments/assets/f0c0997b-6a39-47ea-9eab-a9d947b219b8)

---

### 🇯🇵 日本語

Eclipseプラグイン（Tycho）プロジェクトでバージョンを上げる場合、連動する以下の**9箇所**のファイルをすべて更新する必要があります。
（例：`1.0.5` から `1.0.6` へアップデートする場合）

#### 🔍 実際のコミット例
各ファイルがどのように変更されるか、実際の差分（Diff）は以下のコミット履歴を参考にしてください。
* [4177155: Bump version to 1.0.6](https://github.com/Tatoo2018/JHappy4AI/commit/4177155be4deb4716b6721f3ddd5fc7d6f827956)

#### 📄 対象ファイル
プロジェクト全体のビルドバージョンを管理します。（`pom.xml` には `SNAPSHOT`、Eclipse系ファイルには `.qualifier` を付けます）
* `pom.xml`
* `JHappy4AI-updatesite/category.xml`
* `JHappy4AI-updatesite/pom.xml`
* `JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipseJUnitproject/pom.xml`
* `JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipsePDEproject/pom.xml`
* `com.jhappy.jhappy4ai.feature/feature.xml`
* `com.jhappy.jhappy4ai.feature/pom.xml`

#### ⚠️ 注意
バージョン番号を変更すると、Eclipse上では `MANIFEST.MF` や `pom.xml` がエラー表示になることがありますが、問題ありません。
プロジェクトのクリーン（Clean）や、Eclipseの再起動、あるいは実際のビルドを行うと消えます。
おそらく親の `pom.xml` がEclipseのワークスペース外に配置してあるため、親の `pom.xml` のバージョン番号を変更しても即座にそれに反応できず、親バージョンが不一致となるエラーが表示されるのだと思われます。

![errorimage1](https://github.com/user-attachments/assets/f0c0997b-6a39-47ea-9eab-a9d947b219b8)

---


### 🇨🇳 中文 (简体)

在升级 Eclipse 插件（Tycho）项目的版本时，必须更新以下关联的 **9 个文件**。
（例如：从 `1.0.5` 升级到 `1.0.6` 时）

#### 🔍 实际提交示例
有关每个文件如何修改的实际示例，请参考以下提交历史中的差异（Diff）：
* [4177155: Bump version to 1.0.6](https://github.com/Tatoo2018/JHappy4AI/commit/4177155be4deb4716b6721f3ddd5fc7d6f827956)

#### 📄 目标文件
这些文件管理整个项目的构建版本。（对于 `pom.xml` 请附加 `SNAPSHOT`，对于 Eclipse 元数据文件请附加 `.qualifier`。）
* `pom.xml`
* `JHappy4AI-updatesite/category.xml`
* `JHappy4AI-updatesite/pom.xml`
* `JHappy4AI_eclipseJUnitproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipseJUnitproject/pom.xml`
* `JHappy4AI_eclipsePDEproject/META-INF/MANIFEST.MF`
* `JHappy4AI_eclipsePDEproject/pom.xml`
* `com.jhappy.jhappy4ai.feature/feature.xml`
* `com.jhappy.jhappy4ai.feature/pom.xml`

#### ⚠️ 注意
更改版本号后，Eclipse 中的 `MANIFEST.MF` 或 `pom.xml` 可能会显示错误提示。但这没有关系。
执行项目清理（Clean）、重启 Eclipse 或进行实际构建后，这些错误就会消失。
这可能是因为父 `pom.xml` 放置在 Eclipse 工作空间之外，当父 `pom.xml` 的版本号更改时，Eclipse 无法立即做出反应，从而导致父版本不匹配的错误。

![errorimage1](https://github.com/user-attachments/assets/f0c0997b-6a39-47ea-9eab-a9d947b219b8)