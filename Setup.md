本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## Privacy by Design Foundation scheme manager

### 建立翻譯設定檔

此專案需要將 description.xml 中的文字字串取出，description.xml 是依照各服務建立，因此有既定檔案格式架構。

```xml
<SchemeManager version="7">
	<Id>irma-demo</Id>
	<Url>https://privacybydesign.foundation/schememanager/irma-demo</Url>
	<Demo>true</Demo>
	<Name>
		<en>IRMA Demo</en>
		<nl>IRMA Demo</nl>
	</Name>
	<Description>
		<en>Demo credentials within the IRMA domain</en>
		<nl>Demo IRMA-credentials</nl>
	</Description>
	<TimestampServer>https://irma.sidn.nl/atumd/</TimestampServer>
	<Contact>https://privacybydesign.foundation/</Contact>
</SchemeManager>
```

其中有 en 的標籤才是需要取出翻譯的字串。第一步在取出字串時會將所有的字串取出。

```bash
find ./ -name '*.xml' -exec itstool -l 'zh_Hant' -o ./description.pot {} +;
```

第二步需要過濾出標籤開頭、但在註解最後為 en 的字串，這裡使用 pogrep 並過濾翻譯註解中開頭是 en 的翻譯字串。

```bash
pogrep --search=notes -e '(\/en)$' -i ./description.pot -o ./description_en.pot
```

擷取出來的翻譯檔案 description_en.pot 就會成為翻譯基底檔案。

在 Weblate 建立翻譯專案，以下為所需調整的建立參數。

* 檔案格式：`gettext PO 檔`
* 語言篩選：`^(en|zh_Hant)$`
* 檔案遮罩：`locals/description_*.po`
* 單語言的基底語言檔：`description_en.pot`
