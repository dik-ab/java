# Java + DDD + オニオンアーキテクチャ 学習ガイド

> **対象**: TypeScript経験者がこのプロジェクトのJavaコードを理解するためのガイド。
> コーディング規約（04）・実装パターン（05）・ウォークスルー（05a）の裏側にあるJavaの仕組みを、具体例とTS比較で解説する。

---

## 1. record — TypeScriptの型定義に一番近いやつ

### 基本

Java 16で導入された「不変のデータクラス」。コンストラクタ、getter、equals、hashCode、toStringが自動生成される。

```java
// Java
public record ReservationId(String value) {}

// 使い方
ReservationId id = new ReservationId("01HGX...");
String v = id.value();  // getter（getValue()ではなくvalue()）
```

```typescript
// TypeScriptで言うとこんな感じ
type ReservationId = { readonly value: string };
// ただしTSと違い、Javaのrecordは「クラス」なので new が必要
```

### recordの特性

```java
// 1. 不変（フィールドは全部final）
ReservationId id = new ReservationId("abc");
// id.value = "xyz";  ← コンパイルエラー。変更不可

// 2. 等価性は全フィールドで判定
ReservationId a = new ReservationId("abc");
ReservationId b = new ReservationId("abc");
a.equals(b);  // true（同じ値なら同じもの）

// 3. toStringも自動
System.out.println(a);  // ReservationId[value=abc]
```

### Compact Constructor（バリデーション付きコンストラクタ）

recordにバリデーションを入れたいとき。**不正な値のオブジェクトをそもそも作らせない**。

```java
public record ReservationId(String value) {
    // 「Compact Constructor」— 引数リストを省略した特殊な形
    public ReservationId {
        // ここに書いたコードは、フィールド代入の「前」に実行される
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("ReservationId cannot be blank");
        }
    }
}

// これで、不正なIDは存在できない
new ReservationId("");    // → IllegalArgumentException
new ReservationId(null);  // → IllegalArgumentException
new ReservationId("OK");  // → 成功
```

```typescript
// TSで近いことをやるなら
class ReservationId {
  readonly value: string;
  constructor(value: string) {
    if (!value || value.trim() === '') {
      throw new Error('ReservationId cannot be blank');
    }
    this.value = value;
  }
}
```

### このプロジェクトでのrecordの使い分け

| 用途 | 例 |
|------|-----|
| Value Object | `ReservationId`, `Money`, `TimeSlot` |
| Command DTO | `CreateReservationCommand` |
| Request / Response DTO | `CreateReservationRequest`, `IdResponse` |
| ドメインイベント | `ReservationCreatedEvent` |
| 公開イベント | `ReservationEvents.Created` |

**Entityにはrecordを使わない。** なぜなら、Entityは状態が変わる（予約のステータスがCONFIRMED→CANCELLEDに変わるなど）。recordは不変なので状態変更に向かない。

---

## 2. class — Entityに使う方

### Entityの基本構造

```java
@Getter  // Lombokが全フィールドのgetterを自動生成
public class Reservation extends AggregateRoot {
    private ReservationId id;           // Value Object（不変）
    private ReservationStatus status;   // Enum（状態は変わる）
    private CustomerId customerId;      // Value Object
    private List<ReservationItem> items;

    // コンストラクタはprivate — 外からnewさせない
    private Reservation(ReservationId id, ReservationStatus status, ...) {
        this.id = id;
        this.status = status;
        // ...
    }

    // 新規作成はファクトリメソッド経由
    public static Reservation create(...) {
        // バリデーション
        // ...
        return new Reservation(ReservationId.generate(), ReservationStatus.CONFIRMED, ...);
    }

    // DB復元はreconstitute経由（バリデーションなし）
    public static Reservation reconstitute(...) {
        return new Reservation(id, status, ...);
    }

    // 状態変更はビジネスメソッド経由
    public void cancel(CancelReason reason) {
        if (this.status != ReservationStatus.CONFIRMED) {
            throw new DomainException(...);
        }
        this.status = ReservationStatus.CANCELLED;
        this.registerEvent(new ReservationCancelledEvent(...));
    }
}
```

### record vs class の判断基準

```
そのオブジェクトは...
  IDで識別される？（田中太郎は髪型が変わっても田中太郎）
    → Yes → class（Entity）
  状態が変わる？
    → Yes → class
  不変でOK？
    → Yes → record（Value Object / DTO）
```

### なぜEntityにsetterを使わないのか

```java
// ❌ setter → ルールを迂回できてしまう
reservation.setStatus(ReservationStatus.CANCELLED);
// キャンセル理由なしでキャンセルできてしまう。ルール違反

// ✅ ビジネスメソッド → ルールを強制
reservation.cancel(CancelReason.CUSTOMER_REQUEST);
// cancel()の中でルールチェックしてからstatusを変える
```

```typescript
// TSで言うと、publicなプロパティを直接書き換えるのがNG
reservation.status = 'CANCELLED';  // ❌

// メソッド経由で変更を強制するのがOK
reservation.cancel('CUSTOMER_REQUEST');  // ✅
```

---

## 3. interface — オニオンアーキテクチャの鍵

### 基本

Javaのinterfaceは、TypeScriptのinterfaceとほぼ同じ。「何ができるか」を定義するが、「どうやるか」は書かない。

```java
// Java
public interface ReservationRepository {
    Optional<Reservation> findById(ReservationId id);
    Reservation save(Reservation reservation);
}
```

```typescript
// TypeScript
interface ReservationRepository {
  findById(id: ReservationId): Reservation | undefined;
  save(reservation: Reservation): Reservation;
}
```

### なぜinterfaceがオニオンアーキテクチャで超重要なのか

**依存性逆転（DIP）のすべてはinterfaceで実現される。**

```
// 普通の依存関係（interface なし）
UseCase → JpaRepository → DB
// UseCaseがDB実装を直接知ってる → DBを変えたらUseCaseも壊れる

// 依存性逆転（interface あり）
UseCase → Repository（interface）← JpaRepository → DB
// UseCaseはinterfaceだけ知ってる → DB実装を差し替えてもUseCaseは無影響
```

このプロジェクトでの具体例:

```java
// domain層（内側）でインターフェースを定義
// domain/repository/ReservationRepository.java
public interface ReservationRepository {
    Reservation save(Reservation reservation);
}

// infrastructure層（外側）で実装
// infrastructure/persistence/ReservationJpaRepository.java
@Repository
public class ReservationJpaRepository implements ReservationRepository {
    // JPA（DB技術）を使った実装
    @Override
    public Reservation save(Reservation reservation) {
        ReservationJpaEntity entity = mapper.toEntity(reservation);
        // ... DB保存処理
    }
}
```

**UseCaseは `ReservationRepository`（interface）だけ知っている。** `ReservationJpaRepository`（JPA実装）の存在すら知らない。だからテスト時にはFake実装に差し替えられるし、将来DBを変えてもUseCaseは一切影響を受けない。

```typescript
// TSで言うと、こんなイメージ
// domain層
interface ReservationRepository {
  save(reservation: Reservation): Reservation;
}

// infrastructure層
class ReservationPrismaRepository implements ReservationRepository {
  save(reservation: Reservation): Reservation {
    // Prisma使った実装
  }
}

// UseCase（application層）
class CreateReservationUseCase {
  // interfaceの型で受け取る → 実装を知らない
  constructor(private readonly repo: ReservationRepository) {}
}
```

### このプロジェクトのinterface一覧

| interface | 定義場所 | 実装場所 | 目的 |
|-----------|---------|---------|------|
| `ReservationRepository` | domain/repository/ | infrastructure/persistence/ | 自集約の永続化 |
| `CustomerQueryPort` | application/port/ | infrastructure/adapter/ | 他モジュールのデータ取得 |
| `EventPublisher` | shared/application/ | shared/infrastructure/ | イベント発行の抽象化 |

---

## 4. DI（依存性注入）— Springが「つなぐ」仕組み

### TSとの比較

TypeScriptでは、依存関係を自分でnewしてコンストラクタに渡すことが多い。

```typescript
// TS: 手動で組み立て
const repo = new ReservationPrismaRepository();
const useCase = new CreateReservationUseCase(repo);
```

Javaの Spring Framework は、これを自動でやってくれる。

```java
// Java: Springが自動で注入
@UseCase
@RequiredArgsConstructor  // Lombokがfinalフィールドのコンストラクタを生成
public class CreateReservationUseCase {
    private final ReservationRepository reservationRepository;
    // ↑ Springが ReservationJpaRepository のインスタンスを自動で入れてくれる
}
```

### どうやって「どの実装を入れるか」を決めてるのか

Springは以下の手順で判断する:

1. `ReservationRepository` interfaceの実装クラスを探す
2. `@Repository` や `@Component` が付いたクラスを見つける
3. `ReservationJpaRepository` が `implements ReservationRepository` してるので、これを注入

```java
// このアノテーションが「Springさん、このクラスを管理して」という目印
@Repository  // ← 「このクラスを使ってOK」の宣言
public class ReservationJpaRepository implements ReservationRepository { ... }

@Component   // ← @Repository, @Service, @Controller は全部 @Component の派生
public class CustomerQueryAdapter implements CustomerQueryPort { ... }
```

### アノテーション一覧（このプロジェクトで使うもの）

| アノテーション | 意味 | 使う場所 |
|--------------|------|---------|
| `@UseCase` | UseCaseクラスの目印（中身は@Service） | application/command/, application/query/ |
| `@Service` | サービスクラスの目印 | application/ |
| `@Repository` | DB操作クラスの目印 | infrastructure/persistence/ |
| `@Component` | 汎用的なSpring管理クラス | infrastructure/adapter/ |
| `@RestController` | HTTPのController | presentation/ |
| `@RequiredArgsConstructor` | finalフィールドのコンストラクタ自動生成 | DI対象の全クラス |
| `@Transactional` | トランザクション管理 | UseCase |

### `@RequiredArgsConstructor` の仕組み

```java
// Lombokが生成するコード
@RequiredArgsConstructor
public class CreateReservationUseCase {
    private final ReservationRepository reservationRepository;
    private final CustomerQueryPort customerQueryPort;

    // ↓ Lombokがこれを自動生成してくれる
    // public CreateReservationUseCase(
    //     ReservationRepository reservationRepository,
    //     CustomerQueryPort customerQueryPort
    // ) {
    //     this.reservationRepository = reservationRepository;
    //     this.customerQueryPort = customerQueryPort;
    // }
}
```

---

## 5. Optional — 「nullかもしれない」を型で表現

### TSとの比較

```typescript
// TS: undefinedの可能性を型で表現
function findById(id: string): Customer | undefined { ... }

// 使う側
const customer = findById("123");
if (customer === undefined) {
  throw new Error("Not found");
}
customer.name;  // ← undefinedチェック済みなので安全
```

```java
// Java: Optionalで表現
Optional<Customer> findById(CustomerId id);

// 使う側 — パターン1: 見つからなかったら例外
Customer customer = repo.findById(id)
    .orElseThrow(() -> new DomainException(
        ErrorCode.CUSTOMER_NOT_FOUND, "Customer not found"));

// 使う側 — パターン2: 見つからなかったらデフォルト値
Customer customer = repo.findById(id)
    .orElse(Customer.guest());

// 使う側 — パターン3: 見つかった場合だけ処理
repo.findById(id).ifPresent(customer -> {
    // customerが見つかった時だけ実行
    sendNotification(customer);
});
```

### Optionalのルール（このプロジェクト）

```java
// ✅ 戻り値として使う — これだけ
Optional<Customer> findById(CustomerId id);

// ❌ フィールドに使わない — Serializableじゃないから
private Optional<String> middleName;  // NG
private String middleName;            // OK（nullableなフィールド）

// ❌ 引数に使わない — 呼ぶ側が面倒、Optional自体がnullになり得る
public void process(Optional<String> option);  // NG
public void process(String option);            // OK（nullableな引数）
```

### Optionalの主要メソッド

```java
Optional<Customer> opt = repo.findById(id);

opt.isPresent();            // 値があるか？ boolean
opt.isEmpty();              // 値がないか？ boolean（Java 11+）
opt.get();                  // 値を取得（空ならNoSuchElementException — 基本使わない）
opt.orElseThrow(() -> ex);  // 値があれば返す、なければ例外 ← 一番よく使う
opt.orElse(defaultValue);   // 値があれば返す、なければデフォルト値
opt.map(c -> c.getName());  // 値があれば変換、なければ空のまま
opt.ifPresent(c -> ...);    // 値があれば処理実行
```

---

## 6. Enum — 状態や種別の表現

### 基本

```java
public enum ReservationStatus {
    CONFIRMED,    // 確定
    CANCELLED,    // キャンセル
    COMPLETED,    // 完了
    NO_SHOW       // 無断キャンセル
}

// 使い方
ReservationStatus status = ReservationStatus.CONFIRMED;
status.name();    // "CONFIRMED"（文字列化）
ReservationStatus.valueOf("CONFIRMED");  // 文字列から復元
```

```typescript
// TSのenumとほぼ同じ
enum ReservationStatus {
  CONFIRMED = 'CONFIRMED',
  CANCELLED = 'CANCELLED',
  COMPLETED = 'COMPLETED',
  NO_SHOW = 'NO_SHOW',
}
```

### Enumにメソッドを持たせる（Javaの強み）

TSのenumと違い、JavaのEnumにはメソッドやフィールドを持たせられる。

```java
public enum ReservationType {
    NAMED("指名予約", true),
    FREE("フリー予約", false),
    STANDBY("キャンセル待ち", false);

    private final String displayName;
    private final boolean requiresStaff;

    // コンストラクタ
    ReservationType(String displayName, boolean requiresStaff) {
        this.displayName = displayName;
        this.requiresStaff = requiresStaff;
    }

    public String getDisplayName() { return displayName; }
    public boolean requiresStaff() { return requiresStaff; }
}

// 使い方
ReservationType.NAMED.requiresStaff();     // true
ReservationType.FREE.getDisplayName();     // "フリー予約"
```

### JPA Entity での Enum 保存

```java
// DBにEnum名（文字列）で保存する
@Enumerated(EnumType.STRING)  // "CONFIRMED" として保存
@Column(name = "status")
private ReservationStatus status;

// ❌ EnumType.ORDINAL は使わない（0, 1, 2... で保存 → Enum順序変更で壊れる）
```

---

## 7. Stream API — コレクション操作

### TSのArray methodsとほぼ同じ

```java
// Java: Stream API
List<ReservationId> ids = reservations.stream()
    .filter(r -> r.isActive())          // TSの .filter()
    .map(r -> r.getId())                // TSの .map()
    .toList();                          // TSだと不要（既に配列）

// メソッド参照（ラムダの省略形）
List<ReservationId> ids = reservations.stream()
    .filter(Reservation::isActive)      // r -> r.isActive() の省略
    .map(Reservation::getId)            // r -> r.getId() の省略
    .toList();
```

```typescript
// TypeScript: 同じことをすると
const ids = reservations
  .filter(r => r.isActive())
  .map(r => r.id);
```

### 主要メソッド対応表

| Java Stream | TypeScript Array | 動作 |
|------------|-----------------|------|
| `.filter(x -> ...)` | `.filter(x => ...)` | 条件でフィルタ |
| `.map(x -> ...)` | `.map(x => ...)` | 変換 |
| `.flatMap(x -> ...)` | `.flatMap(x => ...)` | ネスト解除+変換 |
| `.toList()` | （不要） | Listに変換 |
| `.findFirst()` | `.find()` | 最初の1件（Optional） |
| `.anyMatch(x -> ...)` | `.some(x => ...)` | いずれかが条件を満たすか |
| `.allMatch(x -> ...)` | `.every(x => ...)` | 全てが条件を満たすか |
| `.count()` | `.length` | 件数 |
| `.forEach(x -> ...)` | `.forEach(x => ...)` | 各要素に処理 |
| `.reduce(identity, (a,b) -> ...)` | `.reduce((a,b) => ..., init)` | 畳み込み |

### このプロジェクトでのよくあるパターン

```java
// パターン1: 内部イベント → 公開イベント変換（05aのステップ7）
saved.getDomainEvents().stream()
    .filter(ReservationCreatedEvent.class::isInstance)  // 型でフィルタ
    .map(ReservationCreatedEvent.class::cast)           // キャスト
    .map(e -> new ReservationEvents.Created(            // 公開イベントに変換
        e.reservationId().value(),
        e.salonId().value()))
    .forEach(eventPublisher::publish);                  // 発行

// パターン2: リクエストDTOからValue Objectへの変換
List<ReservationItem> items = itemRequests.stream()
    .map(ReservationItem::fromRequest)
    .toList();
```

---

## 8. Generics — 型パラメータ

### TSとほぼ同じ文法

```java
// Java
public interface Repository<T, ID> {
    Optional<T> findById(ID id);
    T save(T entity);
}

// 具体的な型を指定して使う
public interface ReservationRepository extends Repository<Reservation, ReservationId> {
    // findById(ReservationId id) → Optional<Reservation>
    // save(Reservation entity) → Reservation
    // が自動的に型が決まる
}
```

```typescript
// TypeScript: ほぼ同じ
interface Repository<T, ID> {
  findById(id: ID): T | undefined;
  save(entity: T): T;
}

interface ReservationRepository extends Repository<Reservation, ReservationId> {}
```

---

## 9. アノテーション — Javaのデコレータ

### TSのデコレータに相当するもの

```java
@RestController                         // このクラスはHTTP Controller
@RequestMapping("/api/v1/reservations") // ベースURL
@RequiredArgsConstructor                // コンストラクタ自動生成
public class ReservationCommandController {

    @PostMapping                        // POST /api/v1/reservations
    public ResponseEntity<IdResponse> create(
        @RequestHeader("Idempotency-Key") String idempotencyKey,  // ヘッダから取得
        @Valid @RequestBody CreateReservationRequest request       // ボディ→DTO変換
    ) { ... }
}
```

```typescript
// NestJS（TypeScript）だと似てる
@Controller('/api/v1/reservations')
export class ReservationController {
  @Post()
  create(
    @Headers('Idempotency-Key') idempotencyKey: string,
    @Body() request: CreateReservationRequest,
  ) { ... }
}
```

### このプロジェクトで頻出するアノテーション

| アノテーション | 意味 | TSでの近い概念 |
|--------------|------|---------------|
| `@RestController` | HTTP Controller | NestJSの `@Controller` |
| `@PostMapping` / `@GetMapping` | HTTPメソッド | NestJSの `@Post()` / `@Get()` |
| `@RequestBody` | ボディをDTOに変換 | NestJSの `@Body()` |
| `@Valid` | バリデーション実行 | class-validatorの `validate()` |
| `@NotBlank` / `@NotNull` | バリデーションルール | class-validatorの `@IsNotEmpty()` |
| `@Transactional` | トランザクション管理 | TypeORMの `@Transaction()` |
| `@Override` | 親のメソッドを上書き（コンパイラチェック用） | TSには不要 |

---

## 10. sealed interface — 閉じた型の集合（Java 17+）

### 「この型の実装はこれだけ」と宣言する

```java
// Java: permits で実装を限定
public sealed interface ReservationEvent
    permits ReservationCreated, ReservationCancelled {
}

public record ReservationCreated(ReservationId id) implements ReservationEvent {}
public record ReservationCancelled(ReservationId id, CancelReason reason) implements ReservationEvent {}
// これ以外の実装クラスは作れない → コンパイルエラー
```

```typescript
// TSのDiscriminated Unionに近い
type ReservationEvent =
  | { type: 'created'; id: string }
  | { type: 'cancelled'; id: string; reason: string };
```

### switch式でパターンマッチ（Java 21+）

sealedと組み合わせると、switchで全パターンを網羅的に処理できる。

```java
public String toAuditLog(ReservationEvent event) {
    return switch (event) {
        case ReservationCreated(var id) -> "created: " + id.value();
        case ReservationCancelled(var id, _) -> "cancelled: " + id.value();
        // ↑ 全パターンを網羅してるのでdefault不要
        //   新しいイベント型を追加したらコンパイルエラーで教えてくれる
    };
}
```

```typescript
// TSのexhaustive check
function toAuditLog(event: ReservationEvent): string {
  switch (event.type) {
    case 'created': return `created: ${event.id}`;
    case 'cancelled': return `cancelled: ${event.id}`;
    // never型で網羅性チェック
  }
}
```

**なぜこれが便利か**: 新しいイベント型（例: `ReservationModified`）を追加したとき、switchで処理し忘れている箇所をコンパイラが教えてくれる。

---

## 11. 例外処理 — TSのthrowとtry-catch

### 基本的な仕組みはTSと同じ

```java
// 例外を投げる
throw new DomainException(
    ErrorCode.RESERVATION_NOT_FOUND,
    "Reservation not found: " + id.value()
);

// 例外をキャッチ
try {
    externalClient.call(...);
} catch (HttpClientErrorException ex) {
    throw new InfrastructureException(
        ErrorCode.EXTERNAL_API_FAILED, "External API failed", ex);
}
```

### TSとの違い: チェック例外 vs 非チェック例外

Javaには「チェック例外」という概念がある（TSにはない）。

```java
// チェック例外: catchしないとコンパイルエラー
// IOException, SQLExceptionなど
public void readFile() throws IOException {  // throwsで宣言が必要
    // ...
}

// 非チェック例外（RuntimeException）: catchしなくてもOK
// DomainException, IllegalArgumentExceptionなど
public void cancel() {
    throw new DomainException(...);  // throwsの宣言不要
}
```

**このプロジェクトのルール**: ビジネス例外（`DomainException`）も技術例外（`InfrastructureException`）も全て `RuntimeException` の派生。チェック例外は使わない。

### 例外の階層（このプロジェクト）

```
RuntimeException
├── BusinessException           ← 4xx系（業務ルール違反）
│   └── DomainException        ← ドメインルール違反
├── ApplicationServiceException ← 5xx系（アプリ層の技術障害）
└── InfrastructureException     ← 5xx系（外部API障害、DB障害）
```

```java
// 4xx: ビジネスルール違反 → DomainException
if (items.isEmpty()) {
    throw new DomainException(
        ErrorCode.RESERVATION_NO_MENU_ITEMS,
        "At least one reservation item is required");
}

// 5xx: 外部API障害 → InfrastructureException
try {
    externalClient.call(...);
} catch (HttpClientErrorException ex) {
    throw new InfrastructureException(
        ErrorCode.EXTERNAL_API_FAILED, "External API failed", ex);
}

// ❌ NG: 技術障害をDomainExceptionに混ぜない
catch (SQLException ex) {
    throw new DomainException(...);  // DB障害はビジネスルール違反じゃない！
}
```

---

## 12. List / Map / Set — コレクション

### TSの配列・オブジェクトとの対応

```java
// List = TSの配列
List<String> names = List.of("Alice", "Bob");      // 不変リスト
List<String> names = new ArrayList<>();             // 可変リスト
names.add("Alice");

// Map = TSのMap / Record
Map<String, Integer> scores = Map.of("Alice", 100);  // 不変マップ
Map<String, Integer> scores = new HashMap<>();        // 可変マップ
scores.put("Alice", 100);
scores.get("Alice");  // 100

// Set = TSのSet
Set<String> tags = Set.of("VIP", "REGULAR");
```

### 不変コレクションを優先する

```java
// ドメインモデルで外に返すときは不変にする
public List<DomainEvent> getDomainEvents() {
    return Collections.unmodifiableList(domainEvents);
    // ↑ 返されたリストにadd/removeすると例外が出る
}
```

```typescript
// TSで言うと readonly
getDomainEvents(): readonly DomainEvent[] {
  return [...this.domainEvents];  // コピーを返す
}
```

---

## 13. @Transactional — トランザクション管理

### TSでのトランザクションとの比較

```typescript
// TypeScript + Prisma: 手動でトランザクション管理
await prisma.$transaction(async (tx) => {
  const reservation = await tx.reservation.create(...);
  await tx.event.create(...);
  // ↑ どちらかが失敗したら両方ロールバック
});
```

```java
// Java + Spring: アノテーション1つでトランザクション管理
@Transactional  // ← このメソッド全体が1つのトランザクション
public ReservationId execute(CreateReservationCommand command) {
    Reservation reservation = Reservation.create(...);
    reservationRepository.save(reservation);  // ← DB書き込み
    // ↑ もしここで例外が出たら、save()の結果もロールバックされる
    return reservation.getId();
}
// ← メソッドが正常終了したらコミット、例外が出たらロールバック
```

### このプロジェクトのルール

```java
// ✅ UseCaseに @Transactional を付ける
@UseCase
public class CreateReservationUseCase {
    @Transactional
    public ReservationId execute(...) { ... }
}

// ❌ Controllerに付けない（HTTPの都合でトランザクション範囲が決まるのは不適切）
// ❌ Repositoryに付けない（保存だけでなくUseCase全体を1トランザクションにしたい）

// ⚠️ 認可付きUseCaseの場合は自前で付けない
// AuthorizedExecutionTemplate がトランザクションを管理するため
```

---

## 14. JPA Entity — DB操作の仕組み

### ORMの基本（TSのPrisma/TypeORMに相当）

```java
@Entity
@Table(name = "reservations")  // テーブル名
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)  // JPA必須の引数なしコンストラクタ
public class ReservationJpaEntity {

    @Id
    @Column(name = "id", length = 26)
    private String id;                    // 主キー

    @Column(name = "status", nullable = false)
    @Enumerated(EnumType.STRING)          // Enum → 文字列で保存
    private ReservationStatus status;

    @Column(name = "salon_id", nullable = false, length = 26)
    private String salonId;               // ← Value Objectではなく生のString

    @OneToMany(mappedBy = "reservation", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ReservationItemJpaEntity> items = new ArrayList<>();  // 子テーブル

    @Version
    private int version;                  // 楽観ロック用
}
```

```typescript
// Prismaのスキーマに近い概念
model Reservation {
  id          String   @id
  status      String
  salonId     String   @map("salon_id")
  items       ReservationItem[]
  version     Int
}
```

### DDDエンティティとJPAエンティティの違い（超重要）

```
DDDエンティティ（Reservation）:
  - domain/model/ に住んでる
  - ビジネスロジック（cancel(), confirm()）を持つ
  - Value Object（ReservationId, CustomerId）を使う
  - JPAアノテーション一切なし

JPAエンティティ（ReservationJpaEntity）:
  - infrastructure/persistence/ に住んでる
  - ロジックなし、アノテーションだらけ
  - プリミティブ型（String, int）を使う
  - DBテーブルとの対応づけだけが仕事
```

**Mapperが2つを相互変換する:**

```java
// Domain → JPA（保存時）
ReservationJpaEntity entity = mapper.toEntity(reservation);

// JPA → Domain（取得時）
Reservation domain = mapper.toDomain(entity);
```

---

## 15. @Version — 楽観ロック

### 同時更新での競合を防ぐ仕組み

```java
@Version
private int version;
```

**動作の流れ:**

1. AさんがReservation（version=1）を読み込む
2. BさんもReservation（version=1）を読み込む
3. Aさんが更新 → version=2に自動インクリメント → 成功
4. Bさんが更新 → 「version=1のレコードを更新したい」→ DB上はversion=2になってる → **OptimisticLockException** → 失敗

```typescript
// TSのPrismaだと、手動でwhere句に入れる感じ
await prisma.reservation.update({
  where: { id: id, version: 1 },  // versionも条件に入れる
  data: { status: 'CANCELLED', version: { increment: 1 } },
});
// versionが違ったら「更新件数0 → 競合検出」
```

---

## 16. オニオンアーキテクチャ — 全体の構造

### 層の依存関係

```
┌─────────────────────────────────────────┐
│  Presentation層（Controller）            │ ← HTTPの世界
│    依存先: Application層                  │
├─────────────────────────────────────────┤
│  Infrastructure層（JPA, Adapter）         │ ← 技術の世界
│    依存先: Domain層, Application層        │
├─────────────────────────────────────────┤
│  Application層（UseCase）                │ ← 手順の世界
│    依存先: Domain層                      │
├─────────────────────────────────────────┤
│  Domain層（Entity, VO, Repository IF）   │ ← ルールの世界
│    依存先: なし（最も内側）               │
└─────────────────────────────────────────┘
```

**鉄則: 依存は外側→内側の一方通行。内側は外側を知らない。**

### 各層に何を置くか

| 層 | 置くもの | 禁止事項 |
|----|---------|---------|
| **Domain** | Entity, VO, Repository IF, DomainEvent, DomainService | フレームワーク依存（@Entity, @Service等）、他モジュールへの問い合わせ |
| **Application** | UseCase, Command, Port IF, 公開イベント変換 | ビジネスルール（集約の不変条件）の直書き |
| **Infrastructure** | Repository実装, Adapter実装, JPA Entity, Mapper | ビジネスロジック |
| **Presentation** | Controller, Request/Response DTO | ビジネスロジック |

### TSプロジェクトで言い換えると

```
Domain層        = /domain（Entity, VO, Repository interface）
Application層   = /application（UseCase, Port interface）
Infrastructure層 = /infrastructure（Prisma実装, 外部API adapter）
Presentation層  = /api or /routes（Controller, Request/Response型）
```

---

## 17. Spring Modulith — モジュール境界の強制

### モノリスなのにモジュール分離

このプロジェクトは1つのアプリケーション（モノリス）だけど、機能ごとにモジュール分離してる。

```
com.salali/
├── reservation/    ← 予約モジュール
│   ├── api/        ← 他モジュールに公開する窓口（Named Interface）
│   ├── domain/     ← 外部からアクセス不可
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
├── customer/       ← 顧客モジュール
│   ├── api/        ← 他モジュールに公開する窓口
│   └── ...
└── shared/         ← 共通モジュール
```

**ルール: 他モジュールが参照できるのは `api/` パッケージだけ。**

```java
// OK: customer/api/ の公開APIを使う
import com.salali.customer.api.CustomerApi;
import com.salali.customer.api.CustomerDto;

// NG: customer/domain/ の内部クラスを使う → Modulith verifyが検出
import com.salali.customer.domain.model.Customer;  // ❌ 境界違反！
```

```typescript
// TSで言うと、各モジュールのindex.tsでエクスポートしたものだけが公開
// customer/index.ts
export { CustomerApi } from './api/CustomerApi';  // これだけ公開
// domain/Customer.ts は export しない → 外から見えない
```

---

## 18. テストの書き方

### 各層のテスト戦略

| 層 | テスト方法 | 何をテストするか |
|----|-----------|----------------|
| Domain | 純粋なユニットテスト（モック不要） | ビジネスルール |
| Application | Fake Repository + Stub Port | ユースケースの手順 |
| Infrastructure | 統合テスト（Testcontainers） | DB操作の正しさ |
| Presentation | @WebMvcTest | HTTPリクエスト/レスポンスの変換 |

### Domainのテストが一番簡単

```java
@Test
void 予約作成時に明細が0件なら例外() {
    // Arrange — テストデータ準備
    SalonId salonId = new SalonId("salon-1");
    List<ReservationItemRequest> emptyItems = List.of();  // 空リスト

    // Act & Assert — 実行して検証
    assertThrows(DomainException.class, () -> {
        Reservation.create(salonId, ReservationType.NAMED, ..., emptyItems, ...);
    });
    // DBもモックも一切不要。純粋なJavaオブジェクトのテスト
}
```

```typescript
// TSで書くと
test('予約作成時に明細が0件なら例外', () => {
  expect(() => {
    Reservation.create({ salonId: 'salon-1', items: [], ... });
  }).toThrow(DomainException);
});
```

---

## よく使うイディオム集

### null安全なパターン

```java
// 三項演算子（TSと同じ）
String name = customer != null ? customer.getName() : "ゲスト";

// Optional.map で安全に変換
String name = optionalCustomer.map(Customer::getName).orElse("ゲスト");

// nullableなフィールドのValue Object変換
CustomerId customerId = command.customerId() != null
    ? new CustomerId(command.customerId())
    : null;
```

### メソッド参照

```java
// ラムダ式
.map(r -> r.getId())
.filter(r -> r.isActive())

// メソッド参照（同じ意味、短く書ける）
.map(Reservation::getId)
.filter(Reservation::isActive)

// staticメソッドの参照
.map(ReservationItem::fromRequest)

// インスタンスメソッドの参照
.forEach(eventPublisher::publish)
```

### var（型推論）— Java 10+

```java
// 型が明らかな場合はvarで省略できる
var reservation = Reservation.create(...);  // Reservation型
var ids = List.of("a", "b", "c");          // List<String>型
var result = repo.findById(id);            // Optional<Reservation>型

// ただし、型が不明瞭になる場合は明示した方が良い
ReservationCapacityPolicy policy = new ReservationCapacityPolicy();  // 明示
```

```typescript
// TSのlet/constに近い（TSはデフォルトで型推論する）
const reservation = Reservation.create(...);
```
