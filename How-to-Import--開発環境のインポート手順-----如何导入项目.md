## How to Import  開発環境のインポート手順     如何导入项目

---

### 🇺🇸 English

After downloading or cloning the entire repository, please import the following 4 folders individually as **separate Eclipse projects**. Each will function properly as an independent Eclipse project.

* `JHappy4AI_eclipsePDEproject`
* `com.jhappy.jhappy4ai.feature`
* `JHappy4AI-updatesite`
* `JHappy4AI_eclipseJUnitproject`

![devenv](https://github.com/user-attachments/assets/519283d8-44f7-4245-931e-9f01f87274a3)

#### 💡 About the Maven and Tycho Build Configuration
This project uses **"Tycho"** as its build tool, which allows us to build the project via Maven while completely maintaining the standard Eclipse project structure.

* **Root `pom.xml`**: This is used to build the entire project at once using Maven. It is not strictly necessary if you only intend to run or build the projects individually within the Eclipse IDE.
* **The Role of Tycho**: Tycho reads Eclipse-specific files (such as `META-INF/MANIFEST.MF` and `build.properties`—which standard Maven ignores) and resolves the necessary libraries and folder structures for the Maven build.
* **Child `pom.xml` files**: You will notice `pom.xml` files and `target` folders inside the 4 child projects. While they might seem unnecessary for a pure Eclipse project, they must remain there for Tycho to recognize and build the modules correctly.

---

### 🇯🇵 日本語

全体をダウンロード（またはクローン）した後、以下の4つのフォルダをそれぞれ**個別のEclipseプロジェクトとしてインポート**してください。すべて正常なEclipseプロジェクトとして機能します。

* `JHappy4AI_eclipsePDEproject`
* `com.jhappy.jhappy4ai.feature`
* `JHappy4AI-updatesite`
* `JHappy4AI_eclipseJUnitproject`

![devenv](https://github.com/user-attachments/assets/519283d8-44f7-4245-931e-9f01f87274a3)

#### 💡 MavenとTychoによるビルド構成について
当プロジェクトは、Eclipseプロジェクトの体裁（構造）を保ったままMavenからビルドできるように、ビルドツールとして**「Tycho（タイコー）」**を使用しています。

* **ルートの `pom.xml`**: Mavenからプロジェクト全体を一括でビルドするためのものです。Eclipse上で個別に起動やビルドをするだけであれば不要です。
* **Tychoの役割**: 通常のMavenでは使用しないEclipse特有のファイル（`META-INF/MANIFEST.MF` や `build.properties`）をTychoが読み取り、必要なライブラリや独自のフォルダ構成をMaven用に解釈してくれます。
* **子プロジェクトの `pom.xml`**: 上記4つのフォルダ内にも `pom.xml` や `target` フォルダ等が存在します。Eclipse単体のプロジェクトとしては不要なものですが、Tychoを機能させるために各子プロジェクトへの `pom.xml` の配置が必要となっています。

---


### 🇨🇳 中文 (简体)

下载（或克隆）整个仓库后，请将以下 4 个文件夹分别作为**独立的 Eclipse 项目**进行导入。它们都可以作为正常的 Eclipse 项目运行。

* `JHappy4AI_eclipsePDEproject`
* `com.jhappy.jhappy4ai.feature`
* `JHappy4AI-updatesite`
* `JHappy4AI_eclipseJUnitproject`

![devenv](https://github.com/user-attachments/assets/519283d8-44f7-4245-931e-9f01f87274a3)

#### 💡 关于 Maven 和 Tycho 构建配置
本项目使用 **"Tycho"** 作为构建工具，这使得我们在保持 Eclipse 项目原生结构的同时，能够通过 Maven 进行统一构建。

* **根目录的 `pom.xml`**: 用于通过 Maven 一次性构建整个项目。如果您只需在 Eclipse 中单独运行或构建项目，则不需要用到它。
* **Tycho 的作用**: Tycho 会读取 Eclipse 特有的文件（如 `META-INF/MANIFEST.MF` 和 `build.properties`，标准 Maven 通常不使用这些文件），并为 Maven 解析所需的依赖库和 Eclipse 专属的文件夹结构。
* **子项目的 `pom.xml`**: 上述 4 个子文件夹中也包含 `pom.xml` 和 `target` 等文件夹。虽然对于纯粹的 Eclipse 项目来说它们似乎是多余的，但为了让 Tycho 正常工作，每个子项目都必须保留其专属的 `pom.xml`。