# AD-user-provisioning-PowerShell
Active Directoryのユーザー作成やOU作成、権限付与をPowerShellで自動化

# Active Directory User Provisioning Automation

## 概要
Active Directory 環境において、
OU作成・ユーザー作成・グループ付与をPowerShellで自動化する仕組みを構築

## 構成
- Windows Server 2022（Domain Controller）
- Windows 11（Client）
- PowerShell 5.1
- Active Directory Domain Services

## 主な機能
- CSVからユーザー一括作成
- OU存在チェック（冪等性）
- グループ自動追加
- ログ出力・エラー処理

## 想定利用シーン
- 新入社員のアカウント一括作成
- 異動時の権限変更作業
