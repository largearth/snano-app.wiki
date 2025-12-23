Welcome to the snaily wiki!

## 運用ルール

### Issues prefix

- `docs`: ドキュメント整備
- `feat`: 機能追加
- `fix`: 修正系
- `refactor`: リファクタ

## コーディング規約

- コンポーネントは `function` を使うこと
```tsx
function Component() {
  return <div>Sample</div>
}

export { Component }
``` 

- 関数は `const` を使うこと
```ts
const sum = (a: number, b: number): number => {
  return a + b;
}

export { sum }
``` 
- モジュールのエクスポートは原則 `export { sample }` を使用すること
  - Next.jsの App Router において、app/ 配下では export default function を使うこと。（Next.jsのドキュメントに遵守）
- モジュールの `import` をする際の参照パスは `@` エイリアスを使うこと。（`import sample from '@/utils/sample.ts'`）