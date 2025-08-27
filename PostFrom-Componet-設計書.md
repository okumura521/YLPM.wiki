# PostForm コンポーネント設計書

## 1. 概要

PostFormは、SNS投稿管理システムにおける投稿作成・編集を行うReactコンポーネントです。新規投稿作成と既存投稿編集の両方に対応し、複数のSNSプラットフォーム（X、Instagram、Facebook、LINE、Discord、WordPress）への一括・個別投稿機能を提供します。

## 2. 主要機能

### 2.1 投稿作成・編集機能
- 新規投稿作成（isEditing: false）
- 既存投稿編集（isEditing: true）
- プラットフォーム別投稿内容の管理
- 下書き保存機能

### 2.2 AI アシスタント機能
- AI設定状態の確認・表示
- プラットフォーム別コンテンツのAI生成
- ベース内容とAI指示による自動最適化

### 2.3 画像管理機能
- 複数画像のアップロード
- プラットフォーム別画像選択
- 既存画像との統合管理
- Google Drive URL対応

### 2.4 スケジュール機能
- 全プラットフォーム共通スケジュール
- プラットフォーム別個別スケジュール
- JST⇔UTC変換処理

### 2.5 バリデーション機能
- プラットフォーム別文字数制限チェック
- リアルタイム入力検証
- エラー表示・警告機能

## 3. インターフェース定義

### 3.1 Props

```typescript
interface PostFormProps {
  initialData?: PostData | PostData[];  // 初期データ
  onSubmit?: (data: PostData) => void;  // 送信時コールバック
  onCancel?: () => void;                // キャンセル時コールバック
  post?: PostData[];                    // 編集対象投稿配列
  isEditing?: boolean;                  // 編集モードフラグ
}
```

### 3.2 PostData型定義

```typescript
interface PostData {
  id?: string;                          // 投稿ID（編集時）
  content: string;                      // 投稿内容
  scheduleTime?: Date;                  // スケジュール日時
  platforms: string[];                 // 対象プラットフォーム
  channels?: string[];                  // チャンネル情報
  isScheduled: boolean;                 // スケジュール投稿フラグ
  image?: File | null;                  // 単一画像（下位互換）
  images?: File[];                      // 複数画像
  platformContent?: Record<string, string>;        // プラットフォーム別内容
  platformImages?: Record<string, File[]>;         // プラットフォーム別画像
  platformSchedules?: Record<string, {             // プラットフォーム別スケジュール
    date: string;
    time: string;
    enabled: boolean;
  }>;
  imagesCommaSeparated?: string;        // 画像名カンマ区切り
  imagesJsonArray?: string;             // 画像名JSON配列
  status?: "pending" | "sent" | "failed" | "draft";  // 投稿状態
  imageUrl?: string;                    // 既存画像URL（カンマ区切り）
  imageUrls?: string[];                 // 既存画像URL配列
}
```

## 4. 状態管理

### 4.1 基本状態

| 状態名 | 型 | 説明 |
|--------|----|----- |
| activeTab | string | アクティブタブ（"ai"固定） |
| content | string | ベース投稿内容 |
| aiPrompt | string | AI生成用ベース内容・キーワード |
| selectedPlatforms | string[] | 選択済みプラットフォーム |
| isScheduled | boolean | スケジュール投稿フラグ |
| scheduleDate/scheduleTime | string | 共通スケジュール日時 |

### 4.2 AI関連状態

| 状態名 | 型 | 説明 |
|--------|----|----- |
| isGeneratingDraft | boolean | AI生成処理中フラグ |
| aiSettings | any | AI設定情報 |
| aiConfigured | boolean | AI設定完了フラグ |
| loadingAiSettings | boolean | AI設定読み込み中フラグ |
| generatedContent | Record<string, string> | AI生成結果（未使用） |

### 4.3 画像関連状態

| 状態名 | 型 | 説明 |
|--------|----|----- |
| selectedImages | File[] | 新規アップロード画像 |
| imagePreviews | string[] | 画像プレビューURL配列 |
| initialImageUrls | string[] | 既存画像URL配列 |
| platformImages | Record<string, File[]> | プラットフォーム別画像選択 |

### 4.4 プラットフォーム別状態

| 状態名 | 型 | 説明 |
|--------|----|----- |
| platformContent | Record<string, string> | プラットフォーム別投稿内容 |
| platformSchedules | Record<string, {date, time, enabled}> | プラットフォーム別スケジュール |

### 4.5 バリデーション状態

| 状態名 | 型 | 説明 |
|--------|----|----- |
| validationErrors | Record<string, string[]> | プラットフォーム別エラー |

## 5. 主要関数

### 5.1 初期化処理

#### useEffect（編集データ初期化）
- **実行条件**: `post`, `initialData`, `isEditing`の変更時
- **処理内容**:
  - 編集モード時：既存データから状態を復元
  - 新規作成時：状態をクリア
  - プラットフォーム別データの判定と処理
  - 画像URL配列の統合処理

#### useEffect（AI設定読み込み）
- **実行条件**: コンポーネントマウント時（依存配列空）
- **処理内容**:
  - `getUserSettings()`でAI設定取得
  - AI設定完了状態の判定
  - ログ出力とエラーハンドリング

### 5.2 バリデーション関数

#### validateContent(textToValidate?: string)
- **引数**: 検証対象テキスト（省略時はcontent使用）
- **処理**:
  - 選択プラットフォームごとの文字数制限チェック
  - エラー情報の`validationErrors`への設定
- **戻り値**: boolean（全プラットフォーム通過時true）

#### useEffect（リアルタイムバリデーション）
- **実行条件**: `content`, `selectedPlatforms`, `activeTab`の変更時
- **処理**: Manual Entryタブでのリアルタイム検証

### 5.3 画像処理関数

#### handleImageSelect(event: React.ChangeEvent<HTMLInputElement>)
- **処理**:
  - 選択ファイルを`selectedImages`に追加
  - FileReaderでプレビューURL生成
  - `imagePreviews`に追加

#### removeImage(index: number)
- **処理**:
  - 指定インデックスの画像を配列から削除
  - プレビューも同期削除

#### toggleImageForPlatform(imageIndex: number, platform: string)
- **処理**:
  - 指定プラットフォームの画像選択状態を切り替え
  - `platformImages`の更新

#### convertDriveUrl(url: string)
- **処理**: Google Drive URLを表示用URLに変換
- **変換例**: `drive.google.com/file/d/ID` → `lh3.googleusercontent.com/d/ID`

### 5.4 プラットフォーム別操作関数

#### updatePlatformContent(platform: string, content: string)
- **処理**: 指定プラットフォームの投稿内容更新

#### updatePlatformSchedule(platform: string, field: string, value: string | boolean)
- **処理**: 指定プラットフォームのスケジュール設定更新

### 5.5 AI生成関数

#### generateAIDraft()
- **前提条件**:
  - `content`, `aiPrompt`, `selectedPlatforms`が入力済み
  - `aiConfigured`がtrue
- **処理フロー**:
  1. 入力値バリデーション
  2. AI設定確認
  3. `buildPrompt()`でプロンプト構築
  4. `callAI()`でAI API呼び出し
  5. レスポンスの`platformContent`への反映
- **エラーハンドリング**:
  - APIキー無効、レート制限、ネットワークエラーの個別対応
  - ユーザー向けエラーメッセージ表示

### 5.6 送信処理関数

#### handleFormSubmit(isDraft: boolean = false)
- **処理フロー**:
  1. 下書き以外の場合：バリデーション実行
  2. 画像統合処理（新規アップロード + 既存URL）
  3. ベースID生成（編集時は既存ID使用）
  4. 各プラットフォームごとのループ処理：
     - スケジュール日時計算（JST→UTC変換）
     - PostDataオブジェクト構築
     - `onSubmit()`コールバック実行
  5. 成功・失敗のトースト表示

## 6. UI構成

### 6.1 レイアウト構造

```
PostForm
├── AI設定ステータス表示
├── 投稿フォームセクション
│   ├── 1. Target Platforms選択
│   ├── 2. 投稿内容下書き + 転記ボタン
│   ├── 3. AIアシスタント（オプション）
│   │   ├── ベース投稿内容・キーワード
│   │   ├── AIへの指示
│   │   └── プラットフォーム別生成ボタン
│   ├── 4. 画像選択
│   └── 5. プラットフォーム別設定
│       ├── 投稿内容
│       ├── 使用画像選択
│       └── 個別スケジュール
├── バリデーションエラー表示
└── アクションボタン（キャンセル、下書き保存、確定）
```

### 6.2 条件表示ルール

#### AI設定ステータス
- **読み込み中**: ローディングスピナー
- **未設定**: 警告アラート + 設定ページリンク
- **設定済み**: 緑色ステータス + 設定詳細表示

#### プラットフォーム選択
- **編集モード**: 読み取り専用Badge表示
- **新規作成**: PlatformSelectorコンポーネント

#### AIアシスタントセクション
- **未設定時**: グレーアウト + 利用不可メッセージ
- **設定済み時**: 入力フィールド + 生成ボタン

#### プラットフォーム別設定
- **表示条件**: `selectedPlatforms.length > 0`
- **各プラットフォーム**: 個別Cardコンポーネント

## 7. バリデーションルール

### 7.1 プラットフォーム別文字数制限

| プラットフォーム | 最大文字数 | 表示名 |
|-----------------|-----------|--------|
| x | 280 | X (Twitter) |
| instagram | 2,200 | Instagram |
| facebook | 63,206 | Facebook |
| line | 1,000 | LINE |
| discord | 2,000 | Discord |
| wordpress | 100,000 | WordPress |

### 7.2 必須項目チェック
- プラットフォーム選択必須
- AI生成時：ベース内容、AI指示、プラットフォーム必須

## 8. エラーハンドリング

### 8.1 AI生成エラー
- APIキー無効 → 設定確認メッセージ
- レート制限 → 待機メッセージ
- ネットワークエラー → 接続確認メッセージ
- その他 → 汎用エラーメッセージ

### 8.2 送信エラー
- プラットフォーム別エラー表示
- 失敗時も他プラットフォーム処理継続

## 9. 外部依存関係

### 9.1 UIコンポーネント
- shadcn/ui系コンポーネント群
- lucide-react（アイコン）
- framer-motion（アニメーション）

### 9.2 外部関数
- `addPostToGoogleSheet()`: スプレッドシート連携
- `addLogEntry()`: ログ出力
- `getUserSettings()`: 設定取得
- `callAI()`: AI API呼び出し
- `buildPrompt()`: プロンプト構築
- `useToast()`: トースト表示
- `useNavigate()`: ナビゲーション

### 9.3 カスタムコンポーネント
- `PlatformSelector`: プラットフォーム選択UI

## 10. 技術的留意点

### 10.1 状態管理の複雑性
- プラットフォーム別データの一元管理
- 編集時の既存データ復元処理
- 画像データの新規・既存統合

### 10.2 型安全性
- PostData型の複数形式対応
- プラットフォーム名のstring literal型未使用

### 10.3 パフォーマンス
- useEffect依存配列の最適化
- AI設定読み込みの重複防止
- 画像プレビューのメモリ管理

### 10.4 ユーザビリティ
- リアルタイムバリデーション
- 操作フィードバック（ローディング、トースト）
- 既存データの安全な編集体験