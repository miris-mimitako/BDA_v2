Blueprint-Driven Architectureにおける、最も実用的かつ強力な**「Feature 要件定義書（Literate Blueprint）」**のテンプレートと、その記述ルールを提案します。

このフォーマットは、**「人間が意図を書き、AIが実装詳細を埋める」**という協働プロセスに特化しています。

---

# BDA Feature Definition Rules

**（記述ルールガイドライン）**

### 1. Structure Definition の記述ルール (The 3 Laws)

1. **Single Block Principle (一箇所集中の原則)**
* Input(DTO), Domain(Entity), Output(DTO), Interface(Repository) の定義は、**必ず1つのコードブロック内**にまとめて記述してください。ファイルを行き来させないためです。


2. **Pseudo-Code with Types (型付き疑似コード)**
* 自然言語でダラダラ書くのではなく、Python (Pydantic) や TypeScript のような**「型定義言語」**で書いてください。
* AIにとって `title: str (max=100)` は、「タイトルは文字列で100文字以内」という文章よりも遥かに曖昧さがありません。


3. **Docstring Driven (ドキュメントコメント駆動)**
* メソッドの中身（実装）を書く必要はありません。
* 代わりに、**Docstring（コメント）にビジネスルールや制約**を書いてください。AIはこれを読み取ってロジックを実装します。



---

# Feature Definition Template (`.md`)

以下をコピーして `design/features/xxx.md` として使用してください。

```markdown
# Feature: {{機能名 (例: タスクの期限延期)}}

## 1. Context & Intent (背景と意図)
* **User Story**: {{誰が}}、{{何をしたい}}。なぜなら{{理由}}だからだ。
* **Goal**: この機能によって達成されるべき状態。

## 2. Business Flow & Rules (業務フローと制約)
### Flow
1.  **Input**: ユーザーが {{入力項目}} を送信する。
2.  **Validate**: システムは {{バリデーションルール}} を検証する。
3.  **Logic**: {{ドメインロジック (例: 期限が過去ならエラー)}} を実行する。
4.  **Persistence**: データを保存する。
5.  **Output**: {{結果}} を返す。

### Constraints (制約事項)
* * (例) 完了済みのタスクは変更できない。
* (例) 権限がない場合は 403 エラーを返す。

---

## 3. Structure Definition (Code Skeleton)
```python
# --- Common Imports (Conceptual) ---
from shared.types import UserId, DateTime
from pydantic import BaseModel, Field
from typing import Optional, List, Protocol

# ==========================================
# 1. INPUT PORT (Request)
# ==========================================
class {{FeatureName}}Input(BaseModel):
    """
    ユースケースへの入力値
    """
    # field_name: type = Field(..., description="制約")
    target_id: str
    reason: str = Field(..., min_length=10, description="変更理由(必須)")

# ==========================================
# 2. DOMAIN MODEL (Core Logic)
# ==========================================
class {{DomainEntity}}(BaseModel):
    """
    この機能で操作するドメインモデルの構造
    """
    id: str
    status: str
    due_date: DateTime

    def can_extend_due_date(self) -> bool:
        """
        [Rule] 期限延長が可能か判定する
        - 完了済み(COMPLETED)の場合は False
        - 削除済み(DELETED)の場合は False
        """
        pass

    def extend_due_date(self, new_date: DateTime):
        """
        [Action] 期限を変更する
        - can_extend_due_date が True であること前提
        """
        pass

# ==========================================
# 3. OUTPUT PORT (Response)
# ==========================================
class {{FeatureName}}Result(BaseModel):
    """
    クライアントへ返す値
    """
    success: bool
    updated_entity: {{DomainEntity}}
    message: str

# ==========================================
# 4. INTERFACES (Dependencies)
# ==========================================
class {{RepositoryName}}(Protocol):
    """
    データの読み書きインターフェース
    """
    def find_by_id(self, id: str) -> Optional[{{DomainEntity}}]:
        """存在しない場合は None を返す"""
        ...

    def save(self, entity: {{DomainEntity}}) -> None:
        """永続化を実行。楽観排他制御のエラーを投げる可能性がある"""
        ...

```

---

## 4. Implementation Hints (実装ヒント)

* **Error Handling**: {{特定のエラー}} が発生した際は、HTTP {{Status Code}} を返すこと。
* **Performance**: N+1問題に注意。

```

---

# 記述例: 具体的な適用イメージ

もし「タスクの完了 (Complete Todo)」という機能を定義する場合、Structure Definition は以下のようになります。

```python
# ... (前略)

# ==========================================
# 1. INPUT PORT
# ==========================================
class CompleteTodoInput(BaseModel):
    todo_id: str
    completed_at: DateTime = Field(default_factory=now, description="指定がなければ現在時刻")

# ==========================================
# 2. DOMAIN MODEL
# ==========================================
class Todo(BaseModel):
    id: str
    status: str # PENDING | COMPLETED
    sub_tasks: List[SubTask]

    def complete(self):
        """
        [Rule] タスクを完了状態にする
        - 全てのサブタスクが完了していなければ例外(SubTaskIncompleteError)を投げること
        - ステータスを COMPLETED に変更する
        """
        pass

# ==========================================
# 3. INTERFACES
# ==========================================
class TodoRepository(Protocol):
    def get(self, id: str) -> Todo: ...
    def save(self, todo: Todo) -> None: ...

```