# W2Memory Privacy Policy / 隐私政策

_Last updated: 2026-05-09_

## English

W2Memory ("the App") is a vocabulary-learning tool that runs entirely on
your device and your personal iCloud account. We — the developers — do
not collect, store, transmit, sell, or share any of your personal
information.

### What data the App handles

- **Translation requests.** When you tap a word or paste a sentence, the
  text you submit is sent to the LLM provider you configured in the App
  (currently DeepSeek, via `https://api.deepseek.com`). The request is
  authenticated with the API key **you** provide. The developer of
  W2Memory has no access to these requests, the responses, or your API
  key.
- **API key.** Your DeepSeek API key is stored in the iOS / macOS
  Keychain on your device only. It never leaves your device except as
  part of the HTTPS Authorization header sent directly to DeepSeek.
- **Vocabulary, flashcards, and study progress.** All of your saved
  words, definitions, and FSRS scheduling state are stored locally on
  your device using SwiftData, and synced across **your own** Apple
  devices through Apple's iCloud private database (CloudKit). The
  developer of W2Memory has no access to this data.
- **App preferences.** Your chosen theme, source/target language pair,
  and similar UI preferences are stored locally in `UserDefaults`. They
  never leave the device.

### What we do **not** do

- We do not embed any third-party analytics, advertising, attribution,
  or telemetry SDKs.
- We do not link any user identifier (Apple ID, IDFA, IDFV, email, etc.)
  across apps, websites, or third-party data brokers.
- We do not sell, rent, or share any data with anyone.
- We do not maintain any server that holds user data. The standalone
  build of W2Memory has no backend service operated by us.

### Third parties

- **DeepSeek** (`api.deepseek.com`). When you use the translation
  feature, your text is sent directly from your device to DeepSeek under
  the API key you provided. DeepSeek's handling of that request is
  governed by DeepSeek's own privacy policy at
  <https://www.deepseek.com/>.
- **Apple iCloud (CloudKit).** Your vocabulary and learning state are
  synced to your private iCloud database. iCloud's handling of your
  data is governed by Apple's privacy policy at
  <https://www.apple.com/legal/privacy/>.

### Children's privacy

The App does not knowingly collect any data from children under 13. As
described above, the App does not collect personal data from anyone.

### Changes to this policy

If this policy changes materially, we will update the "Last updated"
date at the top of this document and, where required, surface a notice
in the App.

### Contact

For privacy questions, contact: **sikander.hayat@mssm.edu**

---

## 中文

W2Memory（"本应用"）是一款单词学习工具,完全运行在你的设备和你
个人的 iCloud 账户中。我们(开发者)不收集、不存储、不传输、不出售、
不分享你的任何个人信息。

### 本应用处理的数据

- **翻译请求**:当你查询单词或粘贴句子时,文本会通过你在 App 内
  配置的 LLM 服务商(目前为 DeepSeek,接口
  `https://api.deepseek.com`)直接发送。请求使用**你自己**的 API
  key 鉴权。W2Memory 的开发者无法访问这些请求、响应或你的 API key。
- **API key**:你的 DeepSeek API key 仅保存在你设备上的 iOS / macOS
  Keychain 中。除非作为 HTTPS Authorization 请求头直接发往
  DeepSeek,否则不会离开你的设备。
- **生词本、卡片、学习进度**:所有保存的词条、释义、FSRS 调度状态
  通过 SwiftData 存在你设备本地,并通过 Apple 的 iCloud 私有数据库
  (CloudKit)同步到**你本人**的其他 Apple 设备。开发者无法访问。
- **App 偏好**:主题、源/目标语言、UI 偏好等保存在本地
  `UserDefaults`,不离开设备。

### 我们**不会**做的事

- 不接入任何第三方分析、广告、归因、遥测 SDK。
- 不在跨应用、跨网站或第三方数据代理之间关联任何用户标识符(Apple
  ID、IDFA、IDFV、邮箱等)。
- 不出售、不出租、不分享任何数据给任何人。
- 不运营任何持有用户数据的服务器。W2Memory 的 standalone 版本不依赖
  任何由我们运营的后端服务。

### 第三方

- **DeepSeek**(`api.deepseek.com`):使用翻译功能时,你的文本会从
  设备直接发往 DeepSeek,使用你提供的 API key。DeepSeek 对这些请求
  的处理遵循 DeepSeek 自己的隐私政策(<https://www.deepseek.com/>)。
- **Apple iCloud(CloudKit)**:生词本和学习状态同步到你的 iCloud
  私有数据库。iCloud 对数据的处理遵循 Apple 隐私政策
  (<https://www.apple.com/legal/privacy/>)。

### 儿童隐私

本应用不会有意收集 13 岁以下儿童的任何数据。如上所述,本应用不收集
任何人的个人数据。

### 政策变更

如果本政策出现重大变更,我们会更新本文档顶部的 "Last updated" 日期,
并在需要时在 App 内提示。

### 联系方式

隐私问题请联系:**sikander.hayat@mssm.edu**
