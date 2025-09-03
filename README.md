# Roteiro prático — **Contador simples** (passo a passo para codar e entender)

Vou ser objetivo e direto. Siga estes passos no seu ambiente (Node.js instalado).

---

## 1) Criar o projeto (Vite + React)

No terminal:

```bash
# cria o projeto
npm init vite@latest contador-leotech -- --template react

cd contador-leotech
npm install

# iniciar servidor de desenvolvimento
npm run dev
```

Abra `http://localhost:5173` (porta mostrada no terminal).

---

## 2) Estrutura mínima (arquivos que vamos usar)

```
contador-leotech/
├─ index.html
├─ src/
│  ├─ main.jsx
│  ├─ App.jsx
│  ├─ styles.css
│  └─ components/
│     └─ Contador.jsx
```

---

## 3) Componente `Contador.jsx`

Crie `src/components/Contador.jsx` com este código:

```jsx
import React, { useState } from "react";

export default function Contador({ inicial = 0, passo = 1 }) {
  // state local: valor do contador
  const [valor, setValor] = useState(inicial);

  // atualiza usando função (prevState) para evitar problemas de concorrência
  const incrementar = () => setValor(v => v + passo);
  const decrementar = () => setValor(v => v - passo);
  const reset = () => setValor(inicial);

  return (
    <div className="contador">
      <h2>Contador</h2>
      <p>Valor: <strong>{valor}</strong></p>

      <div className="botoes">
        <button aria-label="decrementar" onClick={decrementar}>−</button>
        <button aria-label="incrementar" onClick={incrementar}>+</button>
        <button aria-label="reset" onClick={reset}>Reset</button>
      </div>
    </div>
  );
}
```

**Explicação rápida**:

* `useState(inicial)` cria o estado local `valor` com valor inicial vindo da `prop` `inicial`.
* `incrementar`/`decrementar` usam o *functional update* `setValor(v => v + passo)` — recomendado quando o novo valor depende do anterior.
* `inicial` e `passo` são **props** com valores padrão (`0` e `1`).

---

## 4) Usar o componente em `App.jsx`

Edite `src/App.jsx`:

```jsx
import React from "react";
import Contador from "./components/Contador";
import "./styles.css";

export default function App() {
  return (
    <main>
      <h1>Exemplo: Contador</h1>

      {/* contador com props */}
      <Contador inicial={5} passo={2} />

      {/* contador com valores padrão */}
      <Contador />
    </main>
  );
}
```

Rode a página e verifique dois contadores funcionando (um inicia em 5 e soma 2).

---

## 5) Estilos rápidos (`styles.css`)

Crie `src/styles.css`:

```css
body { font-family: system-ui, Arial; padding: 24px; }
.contador { border: 1px solid #ddd; padding: 12px; margin: 8px 0; width: 220px; }
.botoes button { margin-right: 6px; padding: 6px 10px; }
```

---

## 6) Teste e verificação

* Clique em `+` / `−` / `Reset` e observe o valor.
* Abra DevTools → Components (React DevTools) para inspecionar estado.
* Se quiser ver logs, adicione `console.log(valor)` dentro do componente (apenas para debugging).

---

## 7) Pontos importantes e boas práticas (resumido)

* **Imutabilidade**: não mutacione diretamente `valor`, use `setValor`.
* **Functional update** evita problemas quando várias atualizações ocorrem juntas.
* **Props** são imutáveis dentro do componente; se a prop `inicial` mudar e você quiser que o state acompanhe, use `useEffect` para sincronizar (explico se quiser).
* **Acessibilidade**: botões com `aria-label` e elementos semânticos.

---

## 8) Exercícios rápidos (próximo passo)

1. Adicionar input para alterar `passo` dinamicamente.
2. Persistir o valor no `localStorage` com `useEffect`.
3. Converter para TypeScript (`.tsx`) e tipar props.

Se quiser, eu já gero os trechos para `localStorage` e o input para `passo` — qual desses você prefere agora?
