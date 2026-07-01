# Supabase 勉強会用：社内タスク・業務進捗管理DB 手順書

## 1. このサンプルDBでできること

このサンプルは、社内の業務改善プロジェクトを管理するタスク管理DBです。

主な題材は次の通りです。

- 部署
- 社員
- チーム
- プロジェクト
- プロジェクトメンバー
- タスク
- タスクステータス
- 優先度
- ラベル
- コメント
- 活動ログ

勉強会では、以下を一通り体験できます。

- Supabase SQL Editor からテーブルを作成する
- サンプルデータを投入する
- JOIN を使って一覧を取得する
- GROUP BY で進捗率を集計する
- 本番環境とテスト環境で同じスキーマを作る
- dump / restore の考え方を確認する
- RLS(Row Level Security)で見えるデータを制御する
- テスト環境へデータを移す前にマスキングする考え方を学ぶ

---

## 2. Supabaseでの実行手順

### Step 1：勉強会用プロジェクトを作る

Supabaseで新しいプロジェクトを作成します。

おすすめは、最初から次の2つを作ることです。

- production-demo
- test-demo

実際の本番データは使わず、勉強会用の空プロジェクトで試してください。

---

### Step 2：SQL Editorを開く

Supabase Dashboardで対象プロジェクトを開きます。

その後、SQL Editorを開いて「New query」を選びます。

---

### Step 3：SQLを貼り付けて実行する

`supabase_task_management_seed.sql` の中身をSQL Editorに貼り付けます。

実行すると、以下がまとめて作成されます。

- 12個のテーブル
- サンプル社員20人
- チーム6件
- プロジェクト10件
- タスク150件
- コメント200件
- 活動ログ300件
- インデックス
- RLS用ヘルパー関数
- RLSポリシー

注意：このSQLは既存の同名テーブルを削除します。空の勉強会用プロジェクトで実行してください。

---

## 3. 作成される主なテーブル

| テーブル | 内容 |
|---|---|
| departments | 部署 |
| employees | 社員 |
| teams | チーム |
| team_members | チーム所属 |
| projects | プロジェクト |
| project_members | プロジェクトメンバー |
| task_statuses | タスクステータス |
| task_priorities | 優先度 |
| task_labels | ラベル |
| tasks | タスク |
| task_comments | コメント |
| task_activity_logs | 活動ログ |

---

## 4. 動作確認SQL

### 件数確認

```sql
select 'departments' as table_name, count(*) from public.departments
union all select 'employees', count(*) from public.employees
union all select 'teams', count(*) from public.teams
union all select 'projects', count(*) from public.projects
union all select 'tasks', count(*) from public.tasks
union all select 'task_comments', count(*) from public.task_comments
union all select 'task_activity_logs', count(*) from public.task_activity_logs;
```

想定件数は以下です。

| テーブル | 件数 |
|---|---:|
| departments | 6 |
| employees | 20 |
| teams | 6 |
| projects | 10 |
| tasks | 150 |
| task_comments | 200 |
| task_activity_logs | 300 |

---

### タスク一覧を見る

```sql
select
  t.id,
  p.name as project_name,
  t.title,
  s.name as status,
  pr.name as priority,
  e.full_name as assignee,
  t.due_date
from public.tasks t
join public.projects p on p.id = t.project_id
join public.task_statuses s on s.id = t.status_id
join public.task_priorities pr on pr.id = t.priority_id
left join public.employees e on e.id = t.assignee_employee_id
order by t.due_date asc, t.id asc
limit 20;
```

---

### プロジェクト別の進捗率を見る

```sql
select
  p.name as project_name,
  count(*) as total_tasks,
  count(*) filter (where s.code = 'done') as done_tasks,
  round(
    100.0 * count(*) filter (where s.code = 'done') / nullif(count(*), 0),
    1
  ) as completion_rate_percent
from public.projects p
join public.tasks t on t.project_id = p.id
join public.task_statuses s on s.id = t.status_id
group by p.id, p.name
order by completion_rate_percent desc, total_tasks desc;
```

---

### 期限切れで未完了のタスクを見る

```sql
select
  t.id,
  p.name as project_name,
  t.title,
  s.name as status,
  e.full_name as assignee,
  t.due_date
from public.tasks t
join public.projects p on p.id = t.project_id
join public.task_statuses s on s.id = t.status_id
left join public.employees e on e.id = t.assignee_employee_id
where t.due_date < current_date
  and s.code <> 'done'
order by t.due_date asc;
```

---

## 5. 本番環境・テスト環境の使い分け

勉強会では、次のように進めるとわかりやすいです。

### 本番風DB

- production-demo プロジェクトにSQLを流す
- 「本番に近いデータが入っているDB」として扱う
- 直接編集すると危ない、という前提で説明する

### テストDB

- test-demo プロジェクトにも同じSQLを流す
- SQLの練習や変更検証はこちらで行う
- 本番風データをコピーする場合は、個人情報や機密情報をマスキングする

---

## 6. dump / restore の練習例

ローカルPCに PostgreSQL クライアントがある場合、`pg_dump` と `psql` でエクスポート・リストアを練習できます。

環境変数に接続文字列を入れます。

```bash
export PROD_DB_URL='本番風Supabaseプロジェクトの接続文字列'
export TEST_DB_URL='テストSupabaseプロジェクトの接続文字列'
```

スキーマだけエクスポートする例です。

```bash
pg_dump --schema=public --schema-only --no-owner --no-privileges "$PROD_DB_URL" > schema.sql
```

データだけエクスポートする例です。

```bash
pg_dump --schema=public --data-only --inserts --no-owner --no-privileges "$PROD_DB_URL" > data.sql
```

テスト環境へリストアする例です。

```bash
psql "$TEST_DB_URL" -f schema.sql
psql "$TEST_DB_URL" -f data.sql
```

注意：実務では、本番データをテスト環境に入れる前に、個人情報や機密情報を必ずマスキングしてください。

---

## 7. マスキングSQLの例

本番風データをテスト環境へ移したあと、個人情報をダミー化する例です。

```sql
update public.employees
set
  full_name = 'テストユーザー' || lpad(id::text, 3, '0'),
  email = 'user' || lpad(id::text, 3, '0') || '@example.com',
  auth_user_id = null;

update public.tasks
set
  title = 'サンプルタスク' || lpad(id::text, 3, '0'),
  description = 'テスト環境用にマスキングしたタスク説明です。';

update public.task_comments
set
  body = 'テスト環境用にマスキングしたコメントです。';
```

---

## 8. RLSの考え方

このSQLでは、すべての主要テーブルにRLSを有効化しています。

主なルールは次の通りです。

| 対象 | ルール |
|---|---|
| employees | 自分、同じ部署、管理者は参照できる |
| teams | 自分が所属するチームを参照できる |
| projects | 自分が関係するプロジェクトを参照できる |
| tasks | 自分が関係するプロジェクトのタスクを参照できる |
| task_comments | 見えるタスクのコメントだけ参照できる |
| task_activity_logs | 見えるタスクの活動ログだけ参照できる |
| 管理者 | ほぼ全データを管理できる |

注意：SQL Editorは管理者権限で実行されるため、RLSの挙動確認には向きません。RLSを確認する場合は、Supabase AuthでログインしたユーザーからAPI経由で確認してください。

---

## 9. Supabase Authと社員データを紐づける

このサンプルでは、`employees.auth_user_id` にダミーUUIDを入れています。

実際にSupabase AuthのユーザーでRLSを確認する場合は、Authで作成されたユーザーIDを `employees.auth_user_id` に設定します。

例：

```sql
update public.employees
set auth_user_id = 'ここにauth.users.idを入れる'
where email = 'taro.yamada@example.com';
```

これにより、ログインユーザーと社員レコードが紐づきます。

---

## 10. 勉強会の進め方例

### 1回目：DBを作る

- SQL Editorで一括SQLを実行
- テーブル一覧を確認
- サンプル件数を確認

### 2回目：SQLで業務データを見る

- タスク一覧
- 担当者別タスク
- 期限切れタスク
- プロジェクト別進捗率
- ラベル別タスク件数

### 3回目：安全なDB運用を学ぶ

- 本番環境とテスト環境を分ける
- dump / restore を試す
- 本番データをそのままテストに入れる危険性を確認
- マスキングSQLを試す

### 4回目：RLSを確認する

- Supabase Authユーザーを作る
- employees.auth_user_id と紐づける
- 一般社員、マネージャー、管理者で見えるデータの違いを確認する

---

## 11. よくある確認クエリ

### 担当者別タスク件数

```sql
select
  e.full_name as assignee,
  count(*) as task_count
from public.tasks t
left join public.employees e on e.id = t.assignee_employee_id
group by e.id, e.full_name
order by task_count desc;
```

### ステータス別タスク件数

```sql
select
  s.name as status,
  count(*) as task_count
from public.tasks t
join public.task_statuses s on s.id = t.status_id
group by s.id, s.name, s.sort_order
order by s.sort_order;
```

### ラベル別タスク件数

```sql
select
  l.name as label,
  count(*) as task_count
from public.task_label_links tl
join public.task_labels l on l.id = tl.label_id
group by l.id, l.name
order by task_count desc;
```

---

## 12. 実務で補足したい安全ポイント

実務では、少なくとも次を確認してください。

- 本番DBとテストDBを分ける
- 本番の接続情報を勉強会資料や共有ドキュメントに載せない
- 本番データをテスト環境にコピーする前にマスキングする
- SQL Editorを操作できる人を限定する
- RLSを有効化する
- `service_role` キーをフロントエンドに置かない
- dumpファイルを共有フォルダに放置しない
- 不要になったテストデータ・dumpファイルを削除する
