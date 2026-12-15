# 画面実装マニュアル

画面を作るときによく使う書き方をまとめたものです。ルールの正は[フロントエンド開発規約](https://mbm-projects.github.io/document/front-document)です。

- コードの `Item` は、説明用の架空の名前です。`import` は省略しています
- コードは呼び方を示す例です。そのまま動くことは確認していないため、実装時に確認してください

## 目次

1. [作る手順](#steps)
2. [APIのたたき方：GET](#get)
3. [APIのたたき方：GET以外](#write)
4. [useForm と Controller](#form)
5. [共通エラーハンドリングと HTTP ステータス](#error)
6. [Server Component と Client Component](#component)
7. [送信成功後の動き](#success)
8. [一覧の検索・ページ送り](#list)
9. [編集画面](#edit)
10. [ロールでの出し分け](#role)
11. [画像のアップロード](#upload)
12. [UIを先に作る方法](#ui-first)
13. [よくあるミス](#mistakes)

---

## 1. 作る手順 {#steps}

```
app/src/app/{画面}/
├── page.tsx           # 画面の枠とデータ取得（'use client' は書かない）
├── _components/       # 画面の部品（'use client' はここ）
├── _lib/_hooks/       # useForm、状態、送信処理
├── _lib/_services/    # APIを呼ぶ（1ファイル1関数）
└── _types/index.ts    # 生成型を受けて re-export する
```

1. APIが変わっていたら `npm run generate:api` を実行する
2. `_types` を作る
3. `_services` を作る
4. `_hooks` を作る
5. `_components` と `page.tsx` を作る（部品は `components/ui/common/` を先に確認）
6. `npm run lint` と `npm run build && npm run start` で確認する

---

## 2. APIのたたき方：GET {#get}

流れは `page.tsx → _services → 生成関数` です。

```ts
// _lib/_services/getItems.ts
import "server-only"; // サーバーだけで動くファイルにする

export const fetchItems = async (): Promise<Item[]> => {
  // ブラウザから届いた Cookie から、ログイン情報（access_token）を取り出す
  const cookieStore = await cookies();
  const token = cookieStore.get(ACCESS_TOKEN_COOKIE_NAME)?.value ?? "";

  // Orval の生成関数でAPIを呼ぶ（自分で fetch は書かない）
  const res = await getItems({
    // ログインが必要なAPIは、Cookie を自分で付ける
    headers: { Cookie: `${ACCESS_TOKEN_COOKIE_NAME}=${token}` },
    // 人によって内容が変わるので、キャッシュしない
    cache: "no-store",
  });

  // 2xx 以外は、この中で画面が移動する（下の行には進まない）
  handleApiError(res as Parameters<typeof handleApiError>[0]);

  return res.data.items;
};
```

```tsx
// page.tsx（Server Component）
export default async function ItemsPage() {
  // useEffect を使わず、ここで直接 await する
  const items = await fetchItems();

  // 取得した値は props で部品に渡す
  return <ItemList items={items} />;
}
```

---

## 3. APIのたたき方：GET以外 {#write}

POST・PUT・PATCH・DELETE の流れは `_components → _hooks → _services（Server Action）→ 生成関数` です。

**ログイン後の書き込みには、CSRFトークン（`X-CSRF-TOKEN`）が必要です。** 付けないと403になります。

```ts
// _lib/_services/updateItem.ts
"use server"; // 画面（クライアント）から呼べる Server Action にする
import "server-only";

export const putItem = async (id: number, body: ItemUpdateRequest) => {
  // ログイン情報の Cookie を組み立てる
  const cookieStore = await cookies();
  const token = cookieStore.get(ACCESS_TOKEN_COOKIE_NAME)?.value ?? "";
  const cookie = `${ACCESS_TOKEN_COOKIE_NAME}=${token}`;

  // 1. CSRFトークンを取得する
  const csrf = await getCsrfToken({ headers: { Cookie: cookie }, cache: "no-store" });
  handleApiError(csrf as Parameters<typeof handleApiError>[0]);

  // 2. 書き込みAPIを呼ぶ（Cookie と CSRFトークンの両方を付ける）
  const res = await updateItem(id, body, {
    headers: { Cookie: cookie, "X-CSRF-TOKEN": csrf.data.csrfToken },
  });

  // 3. 画面で扱うステータスは、handleApiError より先に判定する
  if ((res.status as number) === 409) {
    return { fieldErrors: undefined, formError: "すでに登録されています" };
  }

  // 4. 残りは共通処理に任せる（400 の入力エラーだけ fieldErrors が返る）
  const fieldErrors = handleApiError(res as Parameters<typeof handleApiError>[0]);

  // 例外は投げず、画面に伝えたい内容は戻り値で返す
  return { fieldErrors, formError: undefined };
};
```

ログインAPIは手順が違います（`app/src/app/auth/login/` を参照）。

---

## 4. useForm と Controller {#form}

### 4-1. 役割

| 名前 | 役割 | 書く場所 |
| --- | --- | --- |
| `useForm` | フォーム全体の値・エラー・送信中かを管理する | `_hooks` |
| `Controller` | 入力部品1つを `useForm` につなぐ | `_components` |

```
useForm（値を持つ）
   │ control（つなぐための鍵）
Controller（name で項目を指定）
   │ field（value・onChange・onBlur）
Input などの部品（表示と入力）
```

このプロジェクトでは、`register` ではなく `Controller` を使います。

### 4-2. Controller の書き方

```tsx
<Controller
  name="name" // どの項目か（useForm の値のキー名）
  control={control} // useForm と結びつける
  render={({ field }) => (
    // render の中に、表示する部品を書く
    <Input
      id="name"
      name={field.name} // 項目名
      value={field.value} // 今の値（useForm が持っている値）
      onChange={field.onChange} // 入力されたら値を更新する
      onBlur={field.onBlur} // 欄から離れたことを伝える
      error={!!errors.name} // エラーがあれば赤枠にする
    />
  )}
/>
```

| `field` の中身 | 何か | 渡し忘れると |
| --- | --- | --- |
| `value` | 今の値 | `reset` などで値を変えても表示が変わらない |
| `onChange` | 値を更新する関数 | 入力しても値が保存されない |
| `onBlur` | 欄から離れたことを伝える関数 | 「触ったか」の判定ができない |
| `name` | 項目名 | `<input>` に名前が付かない |
| `ref` | 部品への参照 | エラーの欄に自動でフォーカスしない |

`{...field}` と書くと、まとめて渡せます。

### 4-3. 部品ごとの書き方

```tsx
// テキスト入力（Textarea も同じ書き方）
render={({ field }) => (
  <Input value={field.value} onChange={field.onChange} onBlur={field.onBlur} />
)}

// プルダウン（選択肢は options で渡す。値は文字列）
render={({ field }) => (
  <Pulldown
    value={field.value}
    onChange={field.onChange}
    onBlur={field.onBlur}
    options={categoryOptions}
    placeholder="選択してください"
  />
)}

// チェックボックス（Toggle も同じ）
// 値が true / false なので、value ではなく checked に渡す
render={({ field }) => (
  <CheckBox
    label="公開する"
    checked={field.value}
    onChange={field.onChange}
    onBlur={field.onBlur}
  />
)}
```

### 4-4. 変更時に別の処理もしたいとき

```tsx
// 例：学科を変えたら、選んでいたコースを解除する
render={({ field }) => (
  <Pulldown
    value={field.value}
    onChange={(e) => {
      field.onChange(e); // 先に値を更新する（消さないこと）
      onDepartmentChange(); // そのあとに追加の処理をする
    }}
    options={departmentOptions}
  />
)}
```

### 4-5. useForm（`_hooks`）

```ts
// _lib/_hooks/useItemForm.ts

// フォームの値の型（このファイルだけで使うので、ここに書く）
type ItemFormValues = { name: string };

export const useItemForm = (id: number, defaultValues: ItemFormValues) => {
  // defaultValues：最初に表示する値。全項目に指定する
  const form = useForm<ItemFormValues>({ defaultValues });

  // handleSubmit で包むと、入力値が values に入って呼ばれる
  const submit = form.handleSubmit(async (values) => {
    // 前回のエラーを消す
    form.clearErrors();

    // Server Action を呼ぶ
    const result = await putItem(id, { name: values.name });

    // フォーム全体のエラーは root に入れる
    if (result.formError) {
      form.setError("root", { message: result.formError });
      return;
    }
    // 400 の入力エラーを、各欄に反映する
    if (result.fieldErrors) applyFieldErrors(form, result.fieldErrors);
  });

  // <form onSubmit> に渡せるように、Promise を返さない形にする
  const onSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    void submit(e);
  };

  return {
    control: form.control, // Controller に渡す
    errors: form.formState.errors, // 欄ごとのエラーと root
    isSubmitting: form.formState.isSubmitting, // 送信中かどうか
    onSubmit,
  };
};
```

### 4-6. 画面（`_components`）

```tsx
// _components/ItemForm.tsx
"use client"; // 入力やクリックを扱うので、Client Component にする

export function ItemForm({ id, defaultValues }: ItemFormProps) {
  // 状態と送信処理は hooks から受け取る（ここには書かない）
  const { control, errors, isSubmitting, onSubmit } = useItemForm(id, defaultValues);

  return (
    // noValidate：ブラウザ標準の入力チェックを出さない
    <form onSubmit={onSubmit} noValidate>
      {/* htmlFor と Input の id をそろえる */}
      <InputLabel htmlFor="name">名前</InputLabel>
      <Controller
        name="name"
        control={control}
        render={({ field }) => <Input id="name" {...field} error={!!errors.name} />}
      />
      {/* 欄ごとのエラーは、入力欄の直下に出す */}
      {errors.name && <p className="text-destructive text-sm">{errors.name.message}</p>}

      {/* フォーム全体のエラーは、ボタンの上に出す */}
      {errors.root && (
        <p role="alert" className="text-destructive text-sm">
          {errors.root.message}
        </p>
      )}

      {/* loading 中は押せないので、二重送信を防げる */}
      <Button type="submit" loading={isSubmitting}>
        保存
      </Button>
    </form>
  );
}
```

### 4-7. errors（エラーの表示）

`errors` は、今出ているエラーの入れ物です。エラーがある項目だけが入ります。

```ts
// 例：名前の欄だけエラーがあるときの中身
{
  name: {
    type: "server", // どこで付いたエラーか
    message: "名前を入力してください", // 画面に出す文言
  },
}
```

| 何が起きたか | 入れ方 | 表示する場所 |
| --- | --- | --- |
| APIの 400 `VALIDATION_ERROR` | `applyFieldErrors(form, fieldErrors)` | 各欄の下 |
| 送信前に画面で止める | `form.setError("項目名", …)` | 各欄の下 |
| 409 など、欄を特定できない | `form.setError("root", …)` | ボタンの上 |

```ts
// 送信前に止める例（handleSubmit の中。未選択のまま送らない）
if (!values.categoryId) {
  form.setError("categoryId", { message: "カテゴリを選択してください" });
  return; // APIは呼ばない
}
```

401・403・500 などは `errors` に入りません（`handleApiError` が画面を移動します）。

### 4-8. 注意点

- `name` は、APIのリクエストの項目名とそろえる（違うと400のエラーが欄に出ない）
- 数値は文字列で持ち、送信時に `Number()` で変換する
- `defaultValues` に `undefined` を入れない（空欄は `""`、チェックは `false`）
- クライアント側の入力チェックは、基本しない（UX 上必要な画面だけ）

---

## 5. 共通エラーハンドリングと HTTP ステータス {#error}

`_services` でAPIを呼んだら、必ず `handleApiError(res)` を通します。

| ステータス | 起きること | 画面側でやること |
| --- | --- | --- |
| 2xx | 成功（戻り値は `undefined`） | 続きの処理 |
| 400 `VALIDATION_ERROR` | `fieldErrors` が返る | `applyFieldErrors` で各欄に表示 |
| 401 | ログイン画面へ移動 | なし |
| 403 | エラー画面へ移動（権限なし） | なし |
| 404・409・500・その他の400 | エラー画面へ移動（予期せぬエラー） | 画面に出したい場合だけ、先に判定 |
| 0（通信失敗） | エラー画面へ移動 | なし |

守ること：

- 個別の判定は、`handleApiError` より**前**に書く
- `try/catch` は書かない（画面移動が止まる）
- 生成関数はエラーでも例外を投げないので、`status` で判定する

---

## 6. Server Component と Client Component {#component}

| 種類 | 書く場所 | できること |
| --- | --- | --- |
| Server Component（何も書かない） | `page.tsx`、表示だけの部品 | `await` でのデータ取得 |
| Client Component（`'use client'`） | `_components/` | クリック、入力、`useState`、`useForm` |

`'use client'` は、操作が必要な部品にだけ付けます。

Server Component から Client Component に渡す props は次のとおりです。

| 渡せる | 渡せない |
| --- | --- |
| 文字、数値、真偽値、配列、オブジェクト | 関数（`onClick` の処理、`render` を持つ `Table` の `columns` など） |

関数は、Client Component の中で定義します。

---

## 7. 送信成功後の動き {#success}

| やりたいこと | 使うもの | 書く場所 |
| --- | --- | --- |
| 別の画面へ移動する | `redirect()` | `_services` |
| 同じ画面を最新にする | `revalidatePath()` | `_services` |
| 「保存しました」を出す | `useState` | `_hooks` |

```ts
// _services（Server Action）の最後の部分
const fieldErrors = handleApiError(res as Parameters<typeof handleApiError>[0]);
// 入力エラーがあれば、移動も更新もせずに返す
if (fieldErrors) return { fieldErrors, formError: undefined };

// どちらか一方を使う
redirect("/items"); // 一覧へ移動する（この下は実行されない）
// revalidatePath(`/items/${id}`); // この画面のデータを取り直す
```

```ts
// _hooks：成功の表示
const [successMessage, setSuccessMessage] = useState("");

// submit の中で、エラーがなかったとき
setSuccessMessage("保存しました");
```

---

## 8. 一覧の検索・ページ送り {#list}

検索条件とページ番号は、URL（`?title=abc&page=2`）で持ちます。再読み込みしても条件が残ります。

```tsx
// page.tsx
type PageProps = {
  searchParams: Promise<{ title?: string; page?: string }>;
};

export default async function ItemsPage({ searchParams }: PageProps) {
  const { title = "", page } = await searchParams; // URL の条件を受け取る
  const currentPage = Number(page) || 1; // 指定がなければ1ページ目

  const { items, totalPages } = await fetchItems({ title, page: currentPage });

  return (
    <ItemListArea title={title} currentPage={currentPage} totalPages={totalPages}>
      {/* 一覧の部分は children として渡す */}
      <ItemList items={items} />
    </ItemListArea>
  );
}
```

```tsx
// _components/ItemListArea.tsx
"use client";

export function ItemListArea({ title, currentPage, totalPages, children }: ItemListAreaProps) {
  const router = useRouter();
  const pathname = usePathname();
  // isPending：移動先のデータを取っている間は true
  const [isPending, startTransition] = useTransition();
  const { control, handleSubmit } = useForm({ defaultValues: { title } });

  // 条件を URL にして移動する（page.tsx がもう一度動く）
  const move = (nextTitle: string, nextPage: number) => {
    const params = new URLSearchParams({ page: String(nextPage) });
    if (nextTitle) params.set("title", nextTitle);
    startTransition(() => router.push(`${pathname}?${params.toString()}`));
  };

  return (
    <>
      {/* 検索したら1ページ目に戻す */}
      <form onSubmit={(e) => void handleSubmit((values) => move(values.title, 1))(e)}>
        <Controller
          name="title"
          control={control}
          render={({ field }) => <Input {...field} aria-label="名前で検索" />}
        />
        <Button type="submit" loading={isPending}>
          検索
        </Button>
      </form>

      {/* 一覧の部分だけを読み込み中にする */}
      {isPending ? <Loading /> : children}

      <Pagination
        currentPage={currentPage}
        totalPages={totalPages}
        onPageChange={(nextPage) => move(title, nextPage)}
      />
    </>
  );
}
```

---

## 9. 編集画面 {#edit}

流れは「取得 → `defaultValues` に入れる → 保存 → 最新の値にする」です。

```tsx
// app/items/[itemId]/edit/page.tsx
type PageProps = { params: Promise<{ itemId: string }> };

export default async function ItemEditPage({ params }: PageProps) {
  const { itemId } = await params; // URL の値（文字列）
  const item = await fetchItem(Number(itemId));

  // APIの値を、フォームの形にする（null は空文字にする）
  const defaultValues = { name: item.name ?? "" };

  return <ItemForm id={item.id} defaultValues={defaultValues} />;
}
```

`ItemForm` と `useItemForm` は4章と同じです。保存に成功したあとは、次の1行を足します。

```ts
// _hooks の submit の最後（エラーがなかったとき）
// 保存した値を新しい初期値にする。
// 画面を取り直しても、useForm の defaultValues は自動では変わらないため
form.reset(values);
```

---

## 10. ロールでの出し分け {#role}

| 使うもの | 取れる値 | 使いどころ |
| --- | --- | --- |
| レスポンスの `role` / `roles` | そのAPIが返すロール | APIを呼ぶ画面 |
| `getCurrentRole()` | ログイン中のロール1つ | APIを呼ばずに判定したいとき |

```tsx
// page.tsx
const res = await fetchItem(id);

// 値は直接 "ADMIN" と書かず、ROLES を使う
const isAdmin = res.role === ROLES.ADMIN;
// ブース系は複数持てるので、includes で判定する
// const canEdit = res.roles.includes(ROLES.BOOTH_LEADER);

return <ItemDetail item={res.item} isAdmin={isAdmin} />;
```

```tsx
// _components：管理者だけにボタンを出す
{isAdmin && <Button variant="danger">削除</Button>}
```

ボタンを隠すのは見た目だけです。実際の権限チェックはバックエンドが行います。

---

## 11. 画像のアップロード {#upload}

```tsx
// _components：ファイル入力は value を渡さない
<Controller
  name="image"
  control={control}
  render={({ field }) => (
    <input
      type="file"
      accept="image/jpeg,image/png,image/webp" // 選べる形式
      name={field.name}
      onBlur={field.onBlur}
      // 選んだファイルそのものを、フォームの値にする
      onChange={(e) => field.onChange(e.target.files?.[0] ?? null)}
    />
  )}
/>
```

```ts
// _hooks の submit の中
// 大きすぎるファイルは、送る前に止める（上限 5MB）
if (values.image && values.image.size > 5 * 1024 * 1024) {
  form.setError("image", { message: "画像は5MB以下にしてください" });
  return;
}

// ファイルは FormData に入れて Server Action に渡す
const formData = new FormData();
formData.append("name", values.name);
if (values.image) formData.append("image", values.image);
await postItem(formData);
```

```ts
// _services（Server Action）
export const postItem = async (formData: FormData) => {
  // FormData から取り出して、生成関数の形にする
  const body = {
    name: formData.get("name") as string,
    image: (formData.get("image") as File | null) ?? undefined,
  };
  // このあとは3章と同じ（CSRFトークンを取得して createItem(body, ...) を呼ぶ）
  // Content-Type は自分で指定しない
};
```

画像の上限はAPIごとの仕様を確認してください。Server Action で送れる大きさは、`next.config.ts` の `bodySizeLimit`（6MB）までです。

---

## 12. UIを先に作る方法 {#ui-first}

APIの仕様が決まる前は、次のように作ります。型と項目名は、画面の項目から自分で決めます。

| 画面の処理 | 使うもの |
| --- | --- |
| 表示だけ | 定数を props で渡す |
| 送信するフォーム | `useForm` |
| 開閉、表示の切り替え | `useState` |
| 値を画面上で書き換える（既読、承認など） | `useState`（初期値は仮の値） |

```tsx
// page.tsx：仮の値を渡す（あとで fetchItems() に置き換える）
const items = [{ id: 1, name: "サンプル", isRead: false }];
return <ItemList initialItems={items} />;
```

```tsx
// _components：画面上だけで書き換える
const [items, setItems] = useState(initialItems);

const handleRead = (id: number) => {
  // 対象の1件だけを書き換えた、新しい配列を作る
  setItems((prev) => prev.map((item) => (item.id === id ? { ...item, isRead: true } : item)));
};
```

---

## 13. よくあるミス {#mistakes}

| 症状 | 主な原因 |
| --- | --- |
| 書き込みが403になる | CSRFトークンを付けていない |
| GETが401になる | Cookie を付けていない |
| 入力エラーが画面に出ない | フォームの `name` とAPIの項目名が違う |
| 画面が移動しない | `redirect()` を `try/catch` で囲んでいる |
| 409なのにエラー画面になる | `handleApiError` より後で判定している |
| ボタンを連打できる | `loading={isSubmitting}` がない |
| 保存しても表示が古い | `revalidatePath()` や `form.reset()` がない |
