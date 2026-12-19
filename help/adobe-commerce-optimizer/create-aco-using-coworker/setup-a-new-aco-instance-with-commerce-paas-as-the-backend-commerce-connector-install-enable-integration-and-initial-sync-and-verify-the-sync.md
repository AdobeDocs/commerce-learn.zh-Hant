---
title: 安裝Commerce Optimizer聯結器並驗證同步
description: 使用Adobe CX Enterprise Coworker在Commerce PaaS上安裝Commerce Optimizer聯結器、啟用整合，以及驗證初始目錄同步。
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# 安裝Commerce Optimizer聯結器並驗證同步

瞭解Adobe CX Enterprise Coworker如何引導您在雲端基礎結構(PaaS)上的Adobe Commerce上安裝Adobe Commerce Optimizer聯結器、啟用整合，以及驗證初始目錄同步。 此工作階段會在收集連線詳細資料和API認證後繼續此系列。

## 這部影片是給誰看的？

* Adobe Commerce管理員
* 使用Commerce後端設定同事協助的Commerce Optimizer整合的使用者

## 視訊內容

* 在VS Code中使用Co-worker的Composer命令和Copilot來安裝聯結器、驗證本機變更，並將其部署到Commerce Cloud環境。
* 使用為連線收集的組織識別碼、租使用者識別碼、使用者端識別碼和使用者端密碼，啟用與`bin/magento aco:config:init`的整合。 租使用者ID是Commerce Optimizer例項ID。
* 驗證Commerce Admin中的&#x200B;**系統>資料傳輸>資料摘要同步狀態**&#x200B;和Commerce Optimizer中的&#x200B;**資料同步**&#x200B;中的初始同步。

將API認證設為私人，尤其是使用者端密碼。 此聯結器逐步說明適用於Adobe Commerce雲端或自行託管的Commerce後端；如果您使用不同的商務後端，請略過該步驟。

安裝聯結器並驗證目錄同步後，請返回Co-worker以進行實作的下一個步驟。

>[!VIDEO](https://video.tv.adobe.com/v/3510548?captions=chi_hant&learn=on)
