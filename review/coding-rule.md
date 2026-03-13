# 04_coding_standards.md 整合性チェック結果

> 対象: `04_coding_standards.md`（639行）
> クロスリファレンス: `05_implementation_patterns.md`, `05a_walkthrough_reservation_create.md`, `12_backend_directory_structure.md`, `11_context_integration_patterns.md`
> チェック日: 2026-03-13

---

## Issue #1: Port命名規則が実コードと不一致

**行番号**: L33-34

```
| Port Interface（モジュール間） | `{対象ドメイン}Port` | `MenuPort`, `StaffPort` |
| Port Implementation（Adapter） | `{対象ドメイン}Adapter` | `MenuAdapter` |
```

**問題**:
05a・05・12 の全ドキュメントでは `CustomerQueryPort`, `MenuQueryPort`, `StaffQueryPort` という `{対象ドメイン}Query Port` の命名を使用している。04 だけが `MenuPort`, `StaffPort` という短縮形を例示しており、命名規則が一致しない。

11_context_integration_patterns.md（L191）では「命名規則: {対象ドメイン}Port（例: CustomerPort, MenuPort, StaffPort）」と書いた上で、実コード例は `CustomerQueryPort` を使っており、11自体も矛盾している。

**修正案**:

```
| Port Interface（モジュール間） | `{対象ドメイン}{Query/Command}Port` | `CustomerQueryPort`, `MenuQueryPort` |
| Port Implementation（Adapter） | `{対象ドメイン}{Query/Command}Adapter` | `CustomerQueryAdapter` |
```

---

## Issue #2: DomainService デシジョンツリーと対比表の矛盾

**行番号**: L434-448（デシジョンツリー）vs L452-458（対比表）

**デシジョンツリーの分岐**:
```
Q1: そのロジックは状態を変更するか？ → Yes
Q2: 複数の集約にまたがるルールか？ → Yes
→ DomainService
```

**対比表**:
```
| DomainService | 状態変更: しない（計算のみ。結果は UseCase が集約に反映） |
```

**問題**:
デシジョンツリーでは「状態変更する？ → Yes → 複数集約？ → Yes → DomainService」というフローになっているが、対比表では「DomainServiceは状態変更しない」と明記されている。

デシジョンツリーの Q1 が「ロジック全体として状態変更があるか？」を聞いているのか、「この配置先のクラス自体が状態変更するか？」を聞いているのかが曖昧。

**修正案**:
Q1の質問を「そのユースケース全体として状態変更が伴うか？」に変更するか、フロー自体を以下のように修正：

```
Q1: 複数集約にまたがるビジネスルール計算か？ → Yes → DomainService
Q1: → No → Q2: 状態を変更するか？ → Yes → Entity/Aggregate Root
                                     → No → QueryService or UseCase
```

---

## Issue #3: DomainService の具体例がモジュール境界を曖昧にしている

**行番号**: L465-467

```
→ 複数の集約（Reservation, BookingSlot, Staff）の情報が必要
→ でも状態は変更しない（計算だけ）
→ DomainService: BookingSlotCalculator（domain/service/）
```

**問題**:
`Staff` は reservation モジュールとは別のモジュール（staff）に属する可能性が高い。DomainService は `domain/service/` に置かれるため、他モジュールの Port を呼ぶことはできない（domain 層は application 層の Port に依存しない）。

実際には UseCase が Port 経由で Staff 情報を取得し、その結果を DomainService に渡すという流れになるはず。しかしこの例ではその点が省略されており、「DomainService が直接 Staff を参照できる」かのような誤解を招く。

**修正案**:
以下のように UseCase と DomainService の役割分担を明記する：

```
→ UseCase が Port 経由で Staff 情報を取得（StaffQueryPort）
→ DomainService: BookingSlotCalculator に Reservation, BookingSlot, StaffInfo を渡す
→ DomainService は受け取ったデータで計算のみ行う（Port呼び出しはしない）
```

---

## Issue #4: CreateReservationCommand のフィールドが05aと不一致

**行番号**: L139-143

**04 のコード**:
```java
public record CreateReservationCommand(
    String customerId, String salonId,
    LocalDateTime startTime, LocalDateTime endTime,
    List<String> menuItemIds
) {}
```

**05a のコード（L250-262）**:
```java
public record CreateReservationCommand(
    String customerId,
    String salonId,
    LocalDateTime reservedAt,
    String assignedStaffId,
    String reservationType,
    String channel,
    boolean isStandby,
    List<ReservationItemRequest> items,
    String memo,
    String guestName,
    String guestPhone
) {}
```

**問題**:
04 では `startTime/endTime/menuItemIds` だが、05a では `reservedAt/assignedStaffId/items` など全く異なるフィールド構成。05a の方がドメインの実態に即しているため、04 の例が古いか簡略化しすぎている。

なお、05_implementation_patterns.md（L131-137）も04と同じ `startTime/endTime/menuItemIds` 形式を使っている。05と04は「パターン説明用の簡易例」、05aは「実装に近い詳細例」という位置づけの可能性があるが、読者が混乱する。

**修正案**:
- 04/05 の例を05aに合わせて更新する、または
- 「※ 実際のフィールド構成は 05a を参照」というノートを追加する

---

## Issue #5: QueryDaoImpl の命名が他パターンと不整合

**行番号**: L38

```
| QueryDao Interface / Impl（Level 1） | `{名詞}QueryDao` / `QueryDaoImpl` | `CalendarViewQueryDao` |
```

**問題**:
他のパターンでは `ReservationJpaRepository`（Entity名 + 技術名）、`CustomerQueryAdapter`（対象ドメイン + Adapter）のように「何の」実装かを名前に含めている。しかし `QueryDaoImpl` は Entity名/Feature名を含まず、一般的すぎる。

`CalendarViewQueryDao` のImplは `CalendarViewQueryDaoImpl` であるべき。

**修正案**:
```
| QueryDao Interface / Impl（Level 1） | `{名詞}QueryDao` / `{名詞}QueryDaoImpl` | `CalendarViewQueryDao` / `CalendarViewQueryDaoImpl` |
```

---

## Issue #6: View DTO の命名に2パターンあり選択基準がない

**行番号**: L45

```
| View DTO（Level 1 Query） | `{名詞}Dto` / `{名詞}View` | `CalendarViewDto` |
```

**問題**:
`Dto` と `View` の2つのサフィックスが併記されているが、どちらをいつ使うかの判断基準が示されていない。チーム内で命名がばらつく原因になる。

**修正案**:
どちらか一方に統一するか、使い分け基準を明記する。例：
- `{名詞}View`: QueryServiceの戻り値（画面表示用）
- `{名詞}Dto`: モジュール間のデータ転送用

---

## Issue #7: @Value の用途説明が不足

**行番号**: L186

```
| `@Value` | 単純なDTOのみ | Entity, VO（record を優先） |
```

**問題**:
`@Value`（Lombok）は `record` と非常に似た機能を持つ（不変クラス生成）。recordを優先するならば、`@Value` をどのケースで使うべきかの具体例がない。「単純なDTOのみ」とあるが、DTOには record を使うとL123-124に書いてあるため、`@Value` の出番が実質的にない。

**修正案**:
- `@Value` は **非推奨**（record で代替）と明記する、または
- record が使えないケース（Java 16未満の互換性が必要なライブラリ連携など）を具体的に記載する

---

## Issue #8: @Builder の Entity 非推奨に理由がない

**行番号**: L187

```
| `@Builder` | DTO（ファクトリ代替として） | Entity |
```

**問題**:
Entity に `@Builder` を使わない理由が書かれていない。@Data や @Setter は明確に理由が説明されているのに、@Builder だけ理由なし。

**修正案**:
理由を追記。例：
> Entity の生成にはビジネスルール（バリデーション、初期状態の設定、ドメインイベントの発行）が伴うため、`@Builder` ではなくファクトリメソッド（`Reservation.create(...)`）を使う。Builder はバリデーションをバイパスして不完全なオブジェクトを生成できてしまうため。

---

## Issue #9: Entity の id に Long を使用（Value Object ガイダンスと矛盾）

**行番号**: L197, L202

```java
// L197: @Data の悪い例
public class Customer { private Long id; private String name; private String address; }

// L202: @Getter の良い例
@Getter
public class Customer {
    private Long id;  // ← ここ
    ...
```

**問題**:
同じドキュメントの L153 では `private final CustomerId id;` と Value Object を使っているし、L317 では `private ReservationId id;` を使っている。しかし L197・L202 の例では `Long id` をそのまま使っている。

Value Object（§ DDD戦術パターン）で「プリミティブ型の多用は非推奨」「Value Object で型安全に」と説いているのに、手本となる例が `Long id` を使っていると説得力が薄れる。

**修正案**:
L202 の例を `private final CustomerId id;` に変更し、一貫性を保つ。
（L197 はアンチパターン例なので `Long id` のままでもよいが、コメントで「本来は CustomerId を使う」と注釈を入れるとよい）

---

## Issue #10: @Transactional のルールが不完全

**行番号**: 該当記載なし（ドキュメント全体）

**問題**:
04_coding_standards.md には `@Transactional` の使用ルールに関する記載がない。しかし05a のセクション4では、`AuthorizedExecutionTemplate` を使用する UseCase には `@Transactional` を付けてはいけない（テンプレート側が管理するため）というルールが明記されている。

これはコードレビューで頻繁にチェックすべきポイントであり、コーディング規約に含めるべき。

**修正案**:
「アプリケーション層」セクションまたは「コードレビュー・チェックリスト」に以下を追加：

```
### @Transactional の付与ルール

| ケース | @Transactional | 理由 |
|--------|---------------|------|
| Command UseCase（通常） | `@Transactional` | 集約の保存+イベント発行を1トランザクションで |
| Command UseCase（認可テンプレート使用） | **付けない** | AuthorizedExecutionTemplate がトランザクション管理 |
| QueryService | `@Transactional(readOnly = true)` | 読み取り専用の最適化 |
| Repository / Controller | **付けない** | トランザクション境界は UseCase 層 |
```

---

## Issue #11: コードレビューチェックリストに例外分離の観点が重複

**行番号**: L593-594

```
- [must] `BusinessException` と `TechnicalException` の境界を守り、受け取った正規化済み例外を再 wrap していないか
- [must] 技術起因の失敗を `DomainException` などの 4xx 系例外へ混載せず、`ApplicationServiceException` など 5xx 系へ分離しているか
```

**問題**:
L593 で `TechnicalException` というクラス名が登場するが、本文中の例外ハンドリングセクション（L286-303）では `InfrastructureException` が使われている。`TechnicalException` がどこで定義されているか、`InfrastructureException` との関係が不明。

**修正案**:
用語を統一する。`InfrastructureException` と `ApplicationServiceException` に統一するか、例外クラスの階層図を追記する。

---

## まとめ

| # | 行番号 | 深刻度 | 概要 |
|---|--------|--------|------|
| 1 | L33-34 | **High** | Port命名規則が他ドキュメントと不一致 |
| 2 | L434-458 | **High** | DomainService デシジョンツリーと対比表が矛盾 |
| 3 | L465-467 | **Medium** | DomainService の具体例がモジュール境界を曖昧に |
| 4 | L139-143 | **Medium** | CreateReservationCommand のフィールドが05aと乖離 |
| 5 | L38 | **Low** | QueryDaoImpl の命名が一般的すぎる |
| 6 | L45 | **Low** | View DTO の命名に選択基準なし |
| 7 | L186 | **Low** | @Value の存在意義が不明確 |
| 8 | L187 | **Low** | @Builder Entity非推奨の理由が未記載 |
| 9 | L197, L202 | **Medium** | Entity の id が Long（Value Object 方針と矛盾） |
| 10 | 記載なし | **High** | @Transactional ルールがドキュメントに存在しない |
| 11 | L593 | **Low** | TechnicalException が本文の例外クラスと不一致 |
