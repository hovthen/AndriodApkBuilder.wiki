# BugVideo 自动化构建工作流程

## 概述

[BV (Bug Video)](https://github.com/aaa1115910/bv) 是一款十分优秀的 [哔哩哔哩](https://www.bilibili.com/) 的第三方 Android TV 应用，使用 Jetpack Compose 开发，支持 Android 5.0+ 设备。

由于都是随心乱写的代码，该应用程序可能无法在中国大陆区域正常使用。本工作流程皆在帮助大家全自动修复该 BUG 并重新构建和签名 BugVideo 应用程序。此外还支持针对不同的构建通道 (如 Alpha、Release) 和自定义存储库分支 (如 main、master、develop) 进行构建。该工作流程将在 GitHub Actions 上执行,利用 GitHub 仓库中配置的密钥和工具完成整个构建流程。

这个工作流程的主要优点包括:

1. 减轻手动构建和签名 APK 的繁琐设置,提高构建成功率。
2. 可以根据需求灵活地配置构建参数,如选择分支、构建通道等。
3. 工作流程输出清晰,附件下载链接一目了然,方便测试和发布。

## 必备知识

### APK 包输出特点

1. **Lite 渠道 vs Default 渠道**:
   - Lite 渠道只会输出一个通用的 APK 安装包文件。
   - Default 渠道除了通用 APK 安装包文件,还会输出 armeabi-v7a、arm64-v8a、x86 和 x86_64 四种 ABI 的独立 APK 安装包文件。
   - 对于大多数用户来说,Lite 渠道的通用 APK 包已经足够,但 Default 渠道的多 ABI 输出可以确保应用在更多设备上的兼容性。

2. **Release、Alpha 和 Debug 各版本特点**:
   - Release 版本的 APK 包会进行混淆优化,安装包相对较小。适合正式使用。
   - Alpha 版本的 APK 包会进行混淆优化,构建时可选择是否进行签名。安装包相对较小。适合早期尝鲜使用。
   - Debug 版本的 APK 包不会进行混淆,安装包相对较大。适合用于调试目的。
   - 对于开发和测试阶段,Alpha 版本和 Debug 版本更有利于 bug 排查。而 Release 版本则更适合最终用户使用。

### 在 GitHub 仓库中设置机密

参考[官方文档 - 为存储库创建机密](https://docs.github.com/zh/actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-a-repository)

若要在 GitHub 上为个人帐户存储库创建机密或变量，你必须是存储库所有者。 若要在 GitHub 上为组织存储库创建机密或变量，你必须拥有 admin 访问权限。 最后，若要通过 REST API 为个人帐户存储库或组织存储库创建机密或变量，你必须拥有协作者访问权限。

1. 在 GitHub.com 上，导航到存储库的主页。
2. 在存储库名称下，单击 “设置”。 如果看不到“设置”选项卡，请选择“”下拉菜单，然后单击“设置”********。
   ![打开存储库设置](https://docs.github.com/assets/cb-28266/mw-1440/images/help/repository/repo-actions-settings.webp)
3. 存储库标头的屏幕截图，其中显示了选项卡。 “设置”选项卡以深橙色边框突出显示。
4. 在边栏的“安全性”部分中，选择 机密和变量，然后单击 操作。
5. 单击“机密”选项卡。
   ![“Actions 机密和变量”页的屏幕截图](https://docs.github.com/assets/cb-60786/mw-1440/images/help/actions/organization-secrets-tab.webp)
6. 单击“新建存储库机密”。
7. 在“名称”字段中，键入机密的名称。
8. 在“机密”字段中，输入机密的值。
9. 单击“添加机密”。

如果您的存储库具有环境机密或可以访问上级组织的机密，则这些机密也会在此页面上列出。

## 前期准备

### 配置工作流程文件

这个工作流程文件名为 `Build BugVideo.yml`,位于本仓库的 `.github/workflows/` 目录下。

> Build BugVideo - Lite.yml 为该工作流的轻量版本，只会构建 Lite 渠道 APK 应用包。

有两种方式可以获取这个工作流程文件:

1. **Fork 本仓库**:
   - 点击本仓库右上角的 "Fork" 按钮。这将创建一个本仓库的副本,并存放在你自己的 GitHub 账号下。
   - 现在,工作流程文件 `Build BugVideo.yml` 就位于你 fork 的仓库中了，位于仓库的 `.github/workflows/` 目录下。

2. **手动下载工作流程文件**:
   - 如果你只需要使用工作流程文件,而不需要修改代码仓库本身,你也可以选择手动下载该文件。
   - 在 GitHub 网页上,找到本仓库中的 `Build BugVideo.yml` 文件,点击查看原始文件,然后复制全部内容，或点击右上方下载按钮。
   - 将下载的 `Build BugVideo.yml` 文件,手动上传到你自己的 BugVideo 应用程序项目的 `.github/workflows/` 目录下。

### **配置 GitHub 仓库机密**

在启动工作流程之前,需要先在 GitHub 仓库中配置以下机密:

- `SIGNING_PROPERTIES`: 存放应用签名所需的属性文件,包括keystore文件的路径、密码等信息。
- `SIGNING_KEY`: 存放应用签名所需的密钥文件,即 keystore 文件的内容。
- `GOOGLE_SERVICES_JSON`: 存放 Google Services 配置文件的内容,即 `google-services.json` 文件。

下面是需要配置的几个机密的详细说明：

1. **GOOGLE_SERVICES_JSON**: 
   - 要获取这个机密需要的 `google-services.json` 文件内容,需要先在 [Firebase 控制台](https://console.firebase.google.com/) 创建一个新的 Android 应用程序。
   - 在创建应用程序的过程中,你需要输入以下三个包名:
     - `dev.aaa1115910.bv`
     - `dev.aaa1115910.bv.debug`
     - `dev.aaa1115910.bv.r8Test`
   - 创建应用程序后,在应用程序设置中找到并下载 `google-services.json` 文件。
   - 将下载的 `google-services.json` 文件的完整内容复制粘贴到 GitHub 仓库的 `GOOGLE_SERVICES_JSON` 密钥中。
   - 如何在 GitHub 仓库中设置机密,可以参考[官方文档](https://docs.github.com/cn/actions/security-guides/encrypted-secrets)。

2. **SIGNING_PROPERTIES**: 
   - 这个机密需要包含应用签名所需的信息,通常是一个 `signing.properties` 文件。
   - `signing.properties` 文件的格式如下:
     ```
     keystore.path=<你的密钥库文件路径>
     keystore.pwd=<你的密钥密码>
     keystore.alias=<你的密钥别名>
     keystore.alias_pwd=<你的密钥别名密码>
     ```
   - 将这个文件的完整内容复制粘贴到 GitHub 仓库的 `SIGNING_PROPERTIES` 密钥中。
   - 如何在 GitHub 仓库中设置机密,可以参考[官方文档](https://docs.github.com/cn/actions/security-guides/encrypted-secrets)。

3. **SIGNING_KEY**:
   - 这个机密需要包含 `key.jks` 密钥库文件的完整 16 进制字符串内容。
   - 要获取这个 16 进制字符串,可以使用以下步骤:
     - 在 Linux 或 macOS 上,打开终端并运行以下命令:
       ```
       keytool -exportcert -keystore key.jks -outfile key.der
       xxd -p key.der
       ```
     - 在 Windows CMD 上,打开命令提示符并运行以下命令:
       ```
       keytool -exportcert -keystore key.jks -outfile key.der
       certutil -encode key.der key.b64
       ```
     - 在 Windows PowerShell 上,打开 PowerShell 并运行以下命令:
       ```
       keytool -exportcert -keystore key.jks -outfile key.der
       [io.file]::WriteAllBytes("key.b64", [convert]::FromBase64String((Get-Content -Raw key.der)))
       ```
   - 将输出的完整 16 进制字符串复制粘贴到 GitHub 仓库的 `SIGNING_KEY` 密钥中。
   - 如何在 GitHub 仓库中设置机密,可以参考[官方文档](https://docs.github.com/cn/actions/security-guides/encrypted-secrets)。

## 触发工作流程

无论你是 Fork 了整个仓库还是手动下载了工作流程文件,接下来的使用步骤是一样的:

- 在 GitHub 仓库页面,找到 "Actions" 选项卡,你应该能看到 "Build BugVideo" 工作流程。
- 点击 "Run workflow" 按钮,在弹出的对话框中填写需要的参数,如要构建的仓库、分支、构建通道等。
- 填写完成后,点击 "Run workflow" 按钮,工作流程就会开始自动执行。

通过以上步骤,你就可以利用 GitHub Actions 上的本构建工作流程,快速生成适用于不同环境和渠道的 APK 包了。

在手动触发工作流程时,会出现一个对话框,让你输入以下参数:

1. **`repository`**:
   - 默认值为 `"aaa1115910/bv"`，这是[官方 GitHub 仓库](https://github.com/aaa1115910/bv)。
   - 您也可以填入自己的 GitHub 仓库,但格式必须是 `"<用户名>/<仓库名>"`。例如 `"your-username/your-repo"`。
   - 无论使用默认值还是填写自己的仓库,都必须是 GitHub 上的公开仓库,工作流程才能正常访问和拉取代码。
2. **`branch`**:
   - 暂定可选 `"main"`, `"master"`, `"develop"`。
   - `"master"` 和 `"develop"` 是官方仓库中常用的分支名称。
   - `"main"` 分支通常是一些用户 fork 官方仓库后默认使用的分支名称。
   - 无论选择哪个分支,都必须是上述仓库中实际存在的分支,且该分支必须是公开可访问的。
3. **`channel`**:
   - 可选 `"alpha"`, `"release"`, `"alpha-debug"`, `"release-debug"`。
   - `"alpha"`: 编译 Lite 和 Default 渠道的 Alpha 版本 APK 包。
   - `"release"`: 编译 Lite 和 Default 渠道的 Release 版本 APK 包。
   - `"alpha-debug"`: 编译 Lite 和 Default 渠道的 Alpha 和 Debug 版本 APK 包。
   - `"release-debug"`: 编译 Lite 和 Default 渠道的 Release 和 Debug 版本 APK 包。
4. **`isSigningApks`**:
   - 是否对 APK 包进行签名。
   - 如果选择了包含 Release 版本的通道 (即 `"release"` 或 `"release-debug"`),该参数会被忽略,始终会对 APK 包进行签名。这是因为 Release 版本必须进行签名才能安装。
   - 如果选择了不包含 Release 版本的通道 (即 `"alpha"` 或 `"alpha-debug"`),如果设置为 `true`(默认值),则会对 APK 包进行签名;如果设置为 `false`，则不会对 APK 包进行签名。
   - 注意,当需要对 APK 包进行签名时,您必须确保 `SIGNING_PROPERTIES` 和 `SIGNING_KEY` 密钥已经在 GitHub 仓库中正确配置。如果这些密钥未配置或配置不正确,工作流程将无法正常运行。
5. **`GoogleServicesJson`**:
   - 自定义的 `google-services.json` 文件内容,可选。
   - 该参数是必须填写的,要么提供自定义的 `google-services.json` 文件内容,要么确保 `GOOGLE_SERVICES_JSON` 密钥中已经存在相应的内容。如果不填写该参数且 `GOOGLE_SERVICES_JSON` 密钥也为空,工作流程将无法正常运行。
   - 如果填写了这个参数,它将覆盖 `GOOGLE_SERVICES_JSON` 密钥中的内容。如果不填写,则使用 `GOOGLE_SERVICES_JSON` 密钥中的内容。


## 流程运行步骤

### 检查基本配置

根据用户输入的参数进行前期检查，以保证运行能够成功，检测是否缺失必须设置的机密等配置项。

### 构建应用安装包

1. **设置运行环境**
2. **拉取代码**:
   根据输入的 `repository` 和 `branch` 参数,从 GitHub 仓库拉取指定分支的源代码。
3. **调整处理源代码**:
   根据需求对源代码进行一定的修改和处理。导入所需的一些配置和文件。
4. **构建应用**:
   根据选择的 `channel` 参数,使用对应的 Gradle 任务(如 `assembleAlpha`、`assembleRelease`)进行应用程序的构建。
5. **签名 APK**:
   如果需要签名(根据 `isSigningApks` 参数和 `channel` 确定),则使用之前准备好的 `SIGNING_PROPERTIES` 和 `SIGNING_KEY` 密钥对构建的 APK 包进行签名。
6. **上传 APK 包**:
   将构建好的 APK 包上传，作为工作流程的输出 artifact。这个过程会在构建过程中陆续执行。

### 输出更新日志

输出构建版本最后一次提交的更新日志。

### 输出附件列表

输出构建好的 APK 等作为工作流程的 artifact 附件的列表，包含附件名称及下载链接。

您可以点击工作流程 artifact 区域直接下载附件，或点击输出信息列表中的链接进行下载。

## 流程结果输出

### 输出命名规则

工作流程运行完成后,会在摘要中输出所有生成的 APK 包的下载链接。这些链接的命名遵循以下规则:

- `L`: Lite 渠道
- `D`: Default 渠道 
- `Alpha`: Alpha 版本
- `Debug`: Debug 版本
- `Release`: Release 版本
- `Metadata`: 构建元数据
- `Mappings`: R8 混淆映射文件
- `Apk`: APK 包

对于 release 版本,命名规则如下:

- `LReleaseMetadata`: Lite 渠道 Release 版本构建元数据
- `LReleaseApk`: Lite 渠道 Release 版本 APK 包，等同于 (universal) 版本
- `DReleaseMetadata`: Default 渠道 Release 版本构建元数据 
- `DReleaseMappings`: Default 渠道 R8 混淆映射文件
- `DReleaseApks (All)`: Default 渠道 Release 版本所有 APK 包集合的压缩包
- `DReleaseApk (universal)`: Default 渠道 Release 版本通用/默认的 APK 包
- `DReleaseApk (armeabi-v7a)`: Default 渠道 Release 版本 armeabi-v7a ABI 的 APK 包
- `DReleaseApk (arm64-v8a)`: Default 渠道 Release 版本 arm64-v8a ABI 的 APK 包
- `DReleaseApk (x86)`: 默认渠道 Release 版本 x86 ABI 的 APK 包
- `DReleaseApk (x86_64)`: 默认渠道 Release 版本 x86_64 ABI 的 APK 包

通过这些命名规则,您可以快速地判断出需要下载使用哪一个 APK 包或其他文件，知道怎样查看其具体信息,从而方便地进行下载和测试。

## 总结

这个自动化构建工作流程大大简化了 BugVideo 应用程序的构建过程。开发者只需要在 GitHub 仓库中设置几个必要的密钥,就可以通过简单的参数配置,快速生成各种环境和渠道的 APK 包。同时,工作流程的输出信息也非常清晰和易于使用。
