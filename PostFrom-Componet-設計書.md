<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PostForm コンポーネント設計書</h1>
<h2>1. 概要</h2>
<p>PostFormは、SNS投稿管理システムにおける投稿作成・編集を行うReactコンポーネントです。新規投稿作成と既存投稿編集の両方に対応し、複数のSNSプラットフォーム（X、Instagram、Facebook、LINE、Discord、WordPress）への一括・個別投稿機能を提供します。</p>
<h2>2. 主要機能</h2>
<h3>2.1 投稿作成・編集機能</h3>
<ul>
<li>新規投稿作成（isEditing: false）</li>
<li>既存投稿編集（isEditing: true）</li>
<li>プラットフォーム別投稿内容の管理</li>
<li>下書き保存機能</li>
</ul>
<h3>2.2 AI アシスタント機能</h3>
<ul>
<li>AI設定状態の確認・表示</li>
<li>プラットフォーム別コンテンツのAI生成</li>
<li>ベース内容とAI指示による自動最適化</li>
</ul>
<h3>2.3 画像管理機能</h3>
<ul>
<li>複数画像のアップロード</li>
<li>プラットフォーム別画像選択</li>
<li>既存画像との統合管理</li>
<li>Google Drive URL対応</li>
</ul>
<h3>2.4 スケジュール機能</h3>
<ul>
<li>全プラットフォーム共通スケジュール</li>
<li>プラットフォーム別個別スケジュール</li>
<li>JST⇔UTC変換処理</li>
</ul>
<h3>2.5 バリデーション機能</h3>
<ul>
<li>プラットフォーム別文字数制限チェック</li>
<li>リアルタイム入力検証</li>
<li>エラー表示・警告機能</li>
</ul>
<h2>3. インターフェース定義</h2>
<h3>3.1 Props</h3>
<pre><code class="language-typescript">interface PostFormProps {
  initialData?: PostData | PostData[];  // 初期データ
  onSubmit?: (data: PostData) =&gt; void;  // 送信時コールバック
  onCancel?: () =&gt; void;                // キャンセル時コールバック
  post?: PostData[];                    // 編集対象投稿配列
  isEditing?: boolean;                  // 編集モードフラグ
}
</code></pre>
<h3>3.2 PostData型定義</h3>
<pre><code class="language-typescript">interface PostData {
  id?: string;                          // 投稿ID（編集時）
  content: string;                      // 投稿内容
  scheduleTime?: Date;                  // スケジュール日時
  platforms: string[];                 // 対象プラットフォーム
  channels?: string[];                  // チャンネル情報
  isScheduled: boolean;                 // スケジュール投稿フラグ
  image?: File | null;                  // 単一画像（下位互換）
  images?: File[];                      // 複数画像
  platformContent?: Record&lt;string, string&gt;;        // プラットフォーム別内容
  platformImages?: Record&lt;string, File[]&gt;;         // プラットフォーム別画像
  platformSchedules?: Record&lt;string, {             // プラットフォーム別スケジュール
    date: string;
    time: string;
    enabled: boolean;
  }&gt;;
  imagesCommaSeparated?: string;        // 画像名カンマ区切り
  imagesJsonArray?: string;             // 画像名JSON配列
  status?: "pending" | "sent" | "failed" | "draft";  // 投稿状態
  imageUrl?: string;                    // 既存画像URL（カンマ区切り）
  imageUrls?: string[];                 // 既存画像URL配列
}
</code></pre>
<h2>4. 状態管理</h2>
<h3>4.1 基本状態</h3>

状態名 | 型 | 説明
-- | -- | --
activeTab | string | アクティブタブ（"ai"固定）
content | string | ベース投稿内容
aiPrompt | string | AI生成用ベース内容・キーワード
selectedPlatforms | string[] | 選択済みプラットフォーム
isScheduled | boolean | スケジュール投稿フラグ
scheduleDate/scheduleTime | string | 共通スケジュール日時


<h3>7.2 必須項目チェック</h3>
<ul>
<li>プラットフォーム選択必須</li>
<li>AI生成時：ベース内容、AI指示、プラットフォーム必須</li>
</ul>
<h2>8. エラーハンドリング</h2>
<h3>8.1 AI生成エラー</h3>
<ul>
<li>APIキー無効 → 設定確認メッセージ</li>
<li>レート制限 → 待機メッセージ</li>
<li>ネットワークエラー → 接続確認メッセージ</li>
<li>その他 → 汎用エラーメッセージ</li>
</ul>
<h3>8.2 送信エラー</h3>
<ul>
<li>プラットフォーム別エラー表示</li>
<li>失敗時も他プラットフォーム処理継続</li>
</ul>
<h2>9. 外部依存関係</h2>
<h3>9.1 UIコンポーネント</h3>
<ul>
<li>shadcn/ui系コンポーネント群</li>
<li>lucide-react（アイコン）</li>
<li>framer-motion（アニメーション）</li>
</ul>
<h3>9.2 外部関数</h3>
<ul>
<li><code>addPostToGoogleSheet()</code>: スプレッドシート連携</li>
<li><code>addLogEntry()</code>: ログ出力</li>
<li><code>getUserSettings()</code>: 設定取得</li>
<li><code>callAI()</code>: AI API呼び出し</li>
<li><code>buildPrompt()</code>: プロンプト構築</li>
<li><code>useToast()</code>: トースト表示</li>
<li><code>useNavigate()</code>: ナビゲーション</li>
</ul>
<h3>9.3 カスタムコンポーネント</h3>
<ul>
<li><code>PlatformSelector</code>: プラットフォーム選択UI</li>
</ul>
<h2>10. 技術的留意点</h2>
<h3>10.1 状態管理の複雑性</h3>
<ul>
<li>プラットフォーム別データの一元管理</li>
<li>編集時の既存データ復元処理</li>
<li>画像データの新規・既存統合</li>
</ul>
<h3>10.2 型安全性</h3>
<ul>
<li>PostData型の複数形式対応</li>
<li>プラットフォーム名のstring literal型未使用</li>
</ul>
<h3>10.3 パフォーマンス</h3>
<ul>
<li>useEffect依存配列の最適化</li>
<li>AI設定読み込みの重複防止</li>
<li>画像プレビューのメモリ管理</li>
</ul>
<h3>10.4 ユーザビリティ</h3>
<ul>
<li>リアルタイムバリデーション</li>
<li>操作フィードバック（ローディング、トースト）</li>
<li>既存データの安全な編集体験</li>
</ul></body></html><!--EndFragment-->
</body>
</html>