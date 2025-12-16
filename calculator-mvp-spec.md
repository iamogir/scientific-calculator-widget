# Техническое задание: Scientific Calculator Widget — MVP
## 0. Только для меня(Moti)
#TODO Переписать 1.2; 14; 8.2. Placeholder - Переписать/ Дописать плейсхолдер нужен кнопкам: 𝑎/𝑏(!другой UI), √, x², x▫, x⁻¹, log▫. Кнопки:√, log▫ имеют при нажатии только пустой массив, как указанно в 8.2. А 𝑎/𝑏, x², x▫, x⁻¹ Могут иметь как пустой массив, так и нет(использовать уже введённые значения).
4.1 версии v2? Пересмотреть, рассмотреть. Кнопка on вроде не только декоративная а участвует в каком-то шорткате на калькуляторе.

Добавить ограничение по этажности дроби

Проверить все ссылки которые я я скинул Яне на предмет релевантности.

## 1. Обзор

### 1.1. Цель
Минимальный работающий виджет научного калькулятора для встраивания в whiteboard-приложение. Базовая арифметика с Natural Display.

### 1.2. Scope MVP
**Включено:**
- Базовые операции (все белые надписи на кнопках)
- Один режим работы (COMP) - это относится к кнопке mode. Другими словами не реализовывать никакие mode кроме 1, стандартного.
- Тригонометрия (sin, cos, tan)
- Логарифмы (log, ln, log с основанием)
- Natural Display для дробей, степеней, корней
- Навигация кнопками `↑` `↓` `←` `→`
- Базовая обработка ошибок
- Две темы (light/dark)
- Неактивные кнопки отрисованы, но заблокированы

**Исключено из MVP:**
- Поддержка физической клавиатуры (ввод с клавиатуры компьютера)
- Модификаторы SHIFT и ALPHA (кнопки отрисованы, но не работают)
- Кнопка MODE и другие режимы (CMPLX, STAT, EQN, MATRIX, VECTOR)
- Меню SETUP (настройки Deg/Rad, Fix/Sci/Norm, MthIO/LineIO)
- Синхронизация между устройствами
- Гиперболические функции (hyp)
- Обратные тригонометрические (sin⁻¹, cos⁻¹, tan⁻¹) — требуют SHIFT
- Память (M+, RCL)
- CALC, интегрирование (∫)
- ENG, °'" и другие специальные функции

### 1.3. Визуальный стиль
Современный плоский дизайн. **НЕ** копия Casio.

---

## 2. Архитектура

### 2.1. Общая схема

```
┌─────────────────────────────────────────────────────────────────┐
│                       Calculator Widget                          │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Calculator (корневой компонент)         │  │
│  │                                                            │  │
│  │   ┌─────────────────────────────────────────────────────┐ │  │
│  │   │                   Calculator Core                    │ │  │
│  │   │                                                      │ │  │
│  │   │  ┌──────────┐  ┌──────────┐  ┌────────────────┐    │ │  │
│  │   │  │  Engine  │  │ Evaluator│  │ LaTeXFormatter │    │ │  │
│  │   │  │ (владеет │  │          │  │                │    │ │  │
│  │   │  │ состоян.)│  │          │  │                │    │ │  │
│  │   │  └──────────┘  └──────────┘  └────────────────┘    │ │  │
│  │   └─────────────────────────────────────────────────────┘ │  │
│  │                            ▲                               │  │
│  │                            │ (прямой вызов методов)        │  │
│  │                            │                               │  │
│  │   ┌────────────────────────┴────────────────────────────┐ │  │
│  │   │                  Calculator UI                       │ │  │
│  │   │    ┌──────────────┐         ┌──────────────────┐    │ │  │
│  │   │    │   Display    │         │      Keypad      │    │ │  │
│  │   │    └──────────────┘         └──────────────────┘    │ │  │
│  │   └─────────────────────────────────────────────────────┘ │  │
│  │                                                            │  │
│  └───────────────────────────────────────────────────────────┘  │
│                               ▲                                  │
│                               │ bridgeRef                        │
│  ┌────────────────────────────┴──────────────────────────────┐  │
│  │                    CalculatorBridge                        │  │
│  │              (Facade — публичный API виджета)              │  │
│  │                                                            │  │
│  │  • pressKey(key)      — внешний мир вызывает              │  │
│  │  • reset()            — внешний мир вызывает              │  │
│  │  • onResult           — внешний мир получает результаты   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                               ▲                                  │
└───────────────────────────────┼──────────────────────────────────┘
                                │
                         Внешний мир
                    (whiteboard, тесты, etc.)
```

### 2.2. Кто чем владеет

| Компонент | Владеет | Создаётся |
|-----------|---------|-----------|
| **Calculator** (Preact) | Engine, UI компонентами | При монтировании виджета |
| **Engine** | Состоянием (`CalculatorState`), Evaluator, LaTeXFormatter | В `useCalculator` хуке |
| **CalculatorBridge** | Ничем (только ссылка на Engine) | Через `bridgeRef` |
| **Display** | Ничем (только рендер) | Calculator |
| **Keypad** | Ничем (только события) | Calculator |

### 2.3. Поток данных

**Нажатие кнопки → результат на экране:**

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Пользователь нажимает кнопку "5"                            │
│           │                                                      │
│           ▼                                                      │
│  2. Keypad вызывает: onKeyPress('5')                            │
│           │                                                      │
│           ▼                                                      │
│  3. Calculator передаёт в Engine: engine.pressKey('5')          │
│           │                                                      │
│           ▼                                                      │
│  4. Engine обновляет состояние:                                 │
│     • добавляет токен { type: 'number', value: '5' }            │
│     • сдвигает курсор                                           │
│     • вызывает onStateChange(newState)                          │
│           │                                                      │
│           ▼                                                      │
│  5. Calculator получает новое состояние                         │
│           │                                                      │
│           ▼                                                      │
│  6. Display перерендеривается с новым выражением                │
└─────────────────────────────────────────────────────────────────┘
```

**Нажатие "=" → результат вычисления:**

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Пользователь нажимает "="                                   │
│           │                                                      │
│           ▼                                                      │
│  2. Engine.evaluate():                                          │
│     • Evaluator проверяет синтаксис → (ошибка? → Syntax ERROR)     │
│     • Engine вычисляет → (ошибка? → Math ERROR)                 │
│     • LaTeXFormatter форматирует результат                      │
│           │                                                      │
│           ▼                                                      │
│  3. Engine вызывает ОБА callback'а:                             │
│     • onStateChange(state) — для UI (обновить дисплей)          │
│     • onResult(result) — для внешнего мира (вставить на доску)  │
│           │                                                      │
│           ▼                                                      │
│  4. Display показывает результат                                │
│  5. Whiteboard (если подписан) получает LaTeX                   │
└─────────────────────────────────────────────────────────────────┘
```

**Почему два callback'а:**
- `onStateChange` — для внутреннего UI (каждое нажатие кнопки)
- `onResult` — для внешнего мира (только при вычислении "=")

### 2.4. Паттерны

**Facade** — `CalculatorBridge`: единственный публичный интерфейс для внешнего мира. Внутренние компоненты (Engine, Evaluator) недоступны напрямую.

**Result Pattern** — обработка ошибок без исключений:
```typescript
type Result<T> = 
  | { success: true; value: T }
  | { success: false; error: CalculatorError };
```

**Observer** — Engine уведомляет подписчиков через callbacks (`onStateChange`, `onResult`).

### 2.5. Изоляция Core

```typescript
// ✅ Core делает так — не знает кто слушает
this.onStateChange?.(newState);
this.onResult?.(result);

// ❌ Core НЕ делает так — это нарушило бы изоляцию
document.getElementById('display').innerText = result;
this.displayComponent.setState(result);
```

Core не импортирует ничего из UI. Ему передали callbacks — он их вызывает.

### 2.6. Компоненты Core

#### Engine

**Что делает:** Координирует всё. Получает команды, модифицирует AST, вызывает Evaluator, хранит состояние, возвращает результаты.

```typescript
// Упрощённо, что происходит при нажатии кнопки
class Engine {
  pressKey(key: KeyIdentifier) {
    // 1. Модифицируем AST напрямую (вставляем токен в позицию курсора)
    this.insertToken(key);
    // 2. Уведомляем UI
    this.onStateChange?.(this.state);
  }
  
  evaluate() {
    // 1. Проверяем AST на ошибки (незаполненные placeholder'ы)
    // 2. Вычисляем результат обходом дерева
    const result = this.evaluator.compute(this.state.expression);
    // 3. Уведомляем внешний мир
    this.onResult?.(result);
  }
}
```

#### Evaluator — вычислитель AST

**Что делает:** Обходит дерево токенов (AST) и вычисляет результат. Не парсит строки — работает только с готовой структурой.

```
AST (ExpressionToken[])          Результат
         │                           │
         ▼                           ▼
┌─────────────────┐           ┌──────────┐
│    Evaluator    │──────────►│  Decimal │
│  (AST → Number) │           │   или    │
└─────────────────┘           │  Error   │
                              └──────────┘
```

```typescript
// Упрощённый пример
class Evaluator {
  compute(tokens: ExpressionToken[]): Result<Decimal> {
    // Рекурсивный обход дерева
    for (const token of tokens) {
      switch (token.type) {
        case 'number':
          return new Decimal(token.value);
        case 'fraction':
          const num = this.compute(token.numerator);
          const den = this.compute(token.denominator);
          return num.div(den);
        case 'sqrt':
          const arg = this.compute(token.radicand);
          return MathFunctions.sqrt(arg);
        case 'placeholder':
          return { success: false, error: 'SYNTAX_ERROR' };
        // ...
      }
    }
  }
}
```

#### LaTeXFormatter — конвертер AST в LaTeX

**Что делает:** Обходит дерево токенов и генерирует LaTeX-строку для отображения через KaTeX.

```
AST (ExpressionToken[])          LaTeX строка
         │                           │
         ▼                           ▼
┌─────────────────┐           ┌────────────────┐
│  LaTeXFormatter │──────────►│ "\\frac{5}{6}" │
│  (AST → String) │           └────────────────┘
└─────────────────┘
                    │
                    ▼ KaTeX
               ⁵⁄₆ на экране
```

#### Как они работают вместе

**При вводе (нажатие любой кнопки кроме "="):**

```
Нажатие кнопки
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│                        Engine                            │
│                                                          │
│  1. Определяет позицию курсора в AST                    │
│           │                                              │
│           ▼                                              │
│  2. Вставляет/заменяет токен в этой позиции             │
│     (если placeholder — заменяет его)                   │
│           │                                              │
│           ▼                                              │
│  3. Обновляет cursorPath                                │
│           │                                              │
│           ▼                                              │
│  4. LaTeXFormatter генерирует LaTeX для дисплея         │
│           │                                              │
│           ▼                                              │
│  5. Вызывает onStateChange()                            │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**При вычислении (нажатие "="):**

```
Нажатие "="
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│                        Engine                            │
│                                                          │
│  1. Evaluator проверяет AST                             │
│     (есть placeholder? → Syntax ERROR)                  │
│           │                                              │
│           ▼                                              │
│  2. Evaluator рекурсивно вычисляет дерево               │
│     (ошибка вычисления? → Math ERROR)                   │
│           │                                              │
│           ▼                                              │
│  3. LaTeXFormatter форматирует результат                │
│           │                                              │
│           ▼                                              │
│  4. Вызывает onStateChange() и onResult()               │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 3. API виджета

### 3.1. CalculatorBridge

```typescript
interface CalculatorBridge {
  // ══════════════════════════════════════════════
  // ВХОДЯЩИЕ (внешний мир → калькулятор)
  // ══════════════════════════════════════════════
  
  /** Нажатие виртуальной клавиши */
  pressKey(key: KeyIdentifier): void;
  
  /** Сброс калькулятора в начальное состояние */
  reset(): void;
  
  // ══════════════════════════════════════════════
  // ИСХОДЯЩИЕ (калькулятор → внешний мир)
  // ══════════════════════════════════════════════
  
  /** 
   * Коллбэк при КАЖДОМ изменении состояния
   * Используется внутренне для обновления UI
   */
  onStateChange?: (state: CalculatorState) => void;
  
  /** 
   * Коллбэк при вычислении (нажатие =)
   * Используется внешним миром для получения результата
   */
  onResult?: (result: CalculationResult) => void;
}
```

### 3.2. Типы данных

```typescript
/** Результат вычисления */
interface CalculationResult {
  /** Выражение как текст: "1/2 + 1/3" */
  expression: string;
  
  /** Выражение как LaTeX: "\\frac{1}{2} + \\frac{1}{3}" */
  expressionLatex: string;
  
  /** Результат как текст: "5/6" */
  value: string;
  
  /** Результат как LaTeX: "\\frac{5}{6}" */
  valueLatex: string;
  
  /** Числовое значение */
  numericValue: number | null;
  
  /** Флаг успешности */
  success: boolean;
  
  /** Ошибка (если success = false) */
  error?: CalculatorError;
}

/** 
 * Ошибка вычисления
 * 
 * Формат кодов:
 * - code: SCREAMING_SNAKE_CASE (для программной обработки)
 * - message: "Word ERROR" с пробелом (для отображения на экране)
 */
interface CalculatorError {
  code: 'MATH_ERROR' | 'SYNTAX_ERROR' | 'STACK_ERROR' | 'RANGE_ERROR';
  message: string;
  position?: CursorPath;  // Путь к позиции ошибки для Goto
}

/** Идентификаторы клавиш MVP */
type KeyIdentifier = 
  // Цифры и точка
  | '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9' | '.'
  // Базовые операции
  | '+' | '-' | '*' | '/' | '=' | '(' | ')'
  // Степени и корни
  | 'square' | 'pow' | 'sqrt' | 'inverse'
  // Дроби
  | 'frac' | 'StoD'
  // Логарифмы
  | 'log' | 'ln' | 'logbase'
  // Тригонометрия
  | 'sin' | 'cos' | 'tan'
  // Специальные
  | 'neg' | 'exp10' | 'ans'
  // Управление
  | 'AC' | 'DEL'
  // Навигация
  | 'LEFT' | 'RIGHT' | 'UP' | 'DOWN'
  // Неактивные в MVP
  | 'SHIFT' | 'ALPHA' | 'MODE' | 'ON'
  | 'CALC' | 'integrate' | 'hyp' | 'RCL' | 'ENG' | 'M+' | 'dms';
```

### 3.3. Маппинг: кнопка UI → KeyIdentifier

| Кнопка на UI | KeyIdentifier | Описание |
|--------------|---------------|----------|
| `x²` | `'square'` | Квадрат |
| `x▫` | `'pow'` | Произвольная степень |
| `√` | `'sqrt'` | Квадратный корень |
| `x⁻¹` | `'inverse'` | Обратное (1/x) |
| `𝑎/𝑏` | `'frac'` | Ввод дроби |
| `S⇔D` | `'StoD'` | Переключение дробь↔десятичная |
| `log▫` | `'logbase'` | Логарифм с основанием |
| `(－)` | `'neg'` | Унарный минус |
| `×10ˣ` | `'exp10'` | Научная нотация |
| `Ans` | `'ans'` | Последний результат |
| `∫` | `'integrate'` | Интегрирование (неактивна) |
| `M+` | `'M+'` | Память плюс (неактивна) |
| `°'"` | `'dms'` | Градусы/минуты/секунды (неактивна) |

### 3.4. Preact-компонент

```tsx
interface CalculatorProps {
  /** Ссылка на bridge для внешнего управления */
  bridgeRef?: Ref<CalculatorBridge>;
  
  /** Коллбэк при вычислении (нажатие =) — для интеграции с внешним миром */
  onResult?: (result: CalculationResult) => void;
  
  /** Размеры виджета */
  width?: number;   // default: 300
  height?: number;  // default: 450
  
  /** Тема оформления */
  theme?: 'light' | 'dark';
}
```

**Пример использования:**

```tsx
function MyWhiteboard() {
  const calcRef = useRef<CalculatorBridge>(null);
  
  const handleResult = (result: CalculationResult) => {
    if (result.success) {
      // Вставить результат на whiteboard
      insertLatexToCanvas(result.expressionLatex + ' = ' + result.valueLatex);
    }
  };
  
  return (
    <Calculator 
      bridgeRef={calcRef}
      onResult={handleResult}
      theme="dark"
    />
  );
}
```

### 3.5. useCalculator — хук связи UI и Engine

Хук `useCalculator` создаёт Engine, управляет состоянием и обеспечивает реактивность Preact.
\* Для Яны почитай что такое **Реактивность**. Пример, реакт - не реактивен. MobX(стейт менеджер) - реактивен.

```typescript
// src/ui/hooks/useCalculator.ts

import { useState, useRef, useEffect } from 'preact/hooks';
import { useImperativeHandle, Ref } from 'preact/compat';
import { Engine } from '../../core/Engine';
import { CalculatorState, CalculationResult, CalculatorBridge, KeyIdentifier } from '../../types';

interface UseCalculatorOptions {
  bridgeRef?: Ref<CalculatorBridge>;
  onResult?: (result: CalculationResult) => void;
}

export function useCalculator(options: UseCalculatorOptions) {
  const { bridgeRef, onResult } = options;
  
  // Состояние для реактивности Preact
  const [state, setState] = useState<CalculatorState>(initialState);
  
  // Engine создаётся один раз и живёт всё время жизни компонента
  const engineRef = useRef<Engine | null>(null);
  
  if (!engineRef.current) {
    engineRef.current = new Engine({
      // ⚠️ ВАЖНО: создаём новый объект для реактивности
      // Если передать тот же объект, Preact не увидит изменений
      onStateChange: (newState) => setState({ ...newState }),
      onResult: onResult
    });
  }
  
  // Обновляем onResult при изменении пропса
  useEffect(() => {
    if (engineRef.current) {
      engineRef.current.onResult = onResult;
    }
  }, [onResult]);
  
  // Экспортируем методы через bridgeRef для внешнего управления
  useImperativeHandle(bridgeRef, () => ({
    pressKey: (key: KeyIdentifier) => engineRef.current?.pressKey(key),
    reset: () => engineRef.current?.reset()
  }), []);
  
  // Функция для нажатия кнопки (используется Keypad)
  const pressKey = (key: KeyIdentifier) => {
    engineRef.current?.pressKey(key);
  };
  
  return {
    state,      // Текущее состояние для Display
    pressKey    // Функция для Keypad
  };
}

// Начальное состояние
const initialState: CalculatorState = {
  expression: [],
  cursorPath: [0],
  lastAnswer: null,
  history: [],
  historyIndex: -1,
  errorState: null,
  displayResult: null
};
```

**Использование в Calculator.tsx:**

```tsx
// src/ui/Calculator.tsx

import { useCalculator } from './hooks/useCalculator';
import { Display } from './Display';
import { Keypad } from './Keypad';

export function Calculator({ bridgeRef, onResult, theme = 'light' }: CalculatorProps) {
  const { state, pressKey } = useCalculator({ bridgeRef, onResult });
  
  return (
    <div class="calculator" data-theme={theme}>
      <Display 
        expression={state.expression}
        cursorPath={state.cursorPath}
        result={state.displayResult}
        error={state.errorState}
      />
      <Keypad onKeyPress={pressKey} />
    </div>
  );
}
```

**Почему `{ ...newState }` важно:**

```typescript
// ❌ Preact может не увидеть изменений
onStateChange: (state) => setState(state)

// Если Engine мутирует тот же объект:
this.state.cursorPath[0] = 5;
this.onStateChange(this.state);  // setState получает тот же объект
// React/Preact сравнивает по ссылке: oldState === newState → true → нет ре-рендера

// ✅ Создаём новый объект — Preact видит изменения
onStateChange: (newState) => setState({ ...newState })
```

> **Примечание:** Для глубоко вложенных структур (например, `expression`) может потребоваться глубокое клонирование. В MVP достаточно `{ ...newState }`, но при проблемах с ре-рендером используйте `structuredClone(newState)` или библиотеку immer.

> **Примечание от меня для Яны** никаких immer (если не знаешь что это, обязательно почитай __кратко__.) Информация для тебя немного в будующем, обязательно протестируй на отсутствие в этом месте лишних рендеров. И помни всё что тут написано не истина в последней инстанции! Тут предложенно наиболее простое решение. В любом случае скорее всего сначала возможно лучше использовать простое.

---

## 4. Функциональные требования

### 4.1. Операции MVP

**Активные кнопки:**

| Категория | Кнопки | Описание |
|-----------|--------|----------|
| Цифры | `0-9`, `.` | Ввод чисел |
| Арифметика | `+` `−` `×` `÷` | Базовые операции |
| Скобки | `(` `)` | Группировка |
| Степени | `x²`, `x▫` | Квадрат и произвольная степень |
| Корни | `√` | Квадратный корень |
| Обратное | `x⁻¹` | 1/x |
| Дроби | `𝑎/𝑏`, `S⇔D` | Ввод дроби, переключение дробь↔десятичная |
| Логарифмы | `log`, `ln`, `log▫` | Десятичный, натуральный, с основанием |
| Тригонометрия | `sin`, `cos`, `tan` | Базовые тригонометрические |
| Специальные | `(－)`, `×10ˣ`, `Ans` | Минус, научная нотация, последний ответ |
| Управление | `DEL`, `AC` | Удалить символ, очистить всё |
| Навигация | `↑` `↓` `←` `→` | Перемещение курсора |

> **Примечание:** Тригонометрические функции работают в **градусах** (DEG) по умолчанию. Переключение на радианы/грады появится в следующей версии через SETUP меню.

**Неактивные кнопки (отрисованы, заблокированы):**

| Кнопка | Будет в версии |
|--------|----------------|
| `SHIFT`, `ALPHA` | v2 — модификаторы |
| `MODE` | v2 — переключение режимов |
| `CALC`, `∫` | v3 — вычисление, интегрирование |
| `hyp` | v2 — гиперболические функции |
| `RCL`, `M+` | v2 — работа с памятью |
| `ENG` | v2 — инженерная нотация |
| `°'"` | v2 — градусы/минуты/секунды |
| `ON` | Декоративная (виджет всегда включён) |

### 4.2. Natural Display

Выражения отображаются "как в учебнике":

| Ввод | Отображение |
|------|-------------|
| Дробь 1/2 | ½ с горизонтальной чертой |
| Корень √16 | √16 со знаком корня |
| Степень 2^3 | 2³ с верхним индексом |

**Навигация только клавишами:**
- `← →` — горизонтальное перемещение
- `↑ ↓` — вход/выход из структур (числитель ↔ знаменатель)
- Мышь НЕ позволяет кликнуть внутрь выражения

**Курсор:**
- Позиция описывается через `CursorPath` (см. раздел 8.2)
- Визуально — мигающая черта `|`
- KaTeX перерендеривается при каждом изменении

### 4.3. Обработка ошибок MVP

| Ошибка | Когда возникает | Примеры |
|--------|-----------------|---------|
| **Math ERROR** | Математически невозможно | `1÷0`, `√(-1)`, `ln(0)` |
| **Syntax ERROR** | Неправильная структура | `2++3`, `(2+3`, `×5` |
| **Stack ERROR** | Слишком глубокая вложенность | >24 уровней скобок |
| **Range ERROR** | Результат слишком большой/маленький | `10^100` |

**Экран ошибки:**
```
     Math ERROR

  [AC] : Cancel
  [←][→]: Goto
```

**Поведение:**
1. Ввод заблокирован до выбора действия
2. `AC` — полная очистка, возврат к пустому вводу
3. `←` или `→` — возврат к выражению, курсор встаёт в позицию ошибки (Goto)

### 4.4. История вычислений

- `↑` — предыдущее вычисление
- `↓` — следующее / новый ввод
- `ANS` — вставить последний результат
- Хранится до 20 последних вычислений

### 4.5. Сценарии использования

#### Сценарий 1: Ввод дроби `1/2`

```
Действие                    Состояние expression              cursorPath      Дисплей
─────────────────────────────────────────────────────────────────────────────────────
Нажать [𝑎/𝑏]                [{ type:'fraction',               [0,'num',0]     □
                              numerator:[], denominator:[] }]                  ─
                                                                               □
Нажать [1]                  [{ ..., numerator:[{type:'number', [0,'num',1]     1
                              value:'1'}], ... }]                              ─
                                                                               □
Нажать [↓]                  (без изменений)                   [0,'den',0]     1
                                                                               ─
                                                                               |
Нажать [2]                  [{ ..., denominator:[{type:'number',[0,'den',1]    1
                              value:'2'}] }]                                   ─
                                                                               2
Нажать [→]                  (без изменений)                   [1]             1
                                                                               ─ |
                                                                               2
```

#### Сценарий 2: S⇔D (переключение дробь ↔ десятичная)

**Работает только для РЕЗУЛЬТАТА, не для выражения.**

```
Ввод: 1 [𝑎/𝑏] 2 [=]
Результат: 1/2

Нажать [S⇔D]:
Результат: 0.5

Нажать [S⇔D] снова:
Результат: 1/2
```

**Engine хранит результат в обоих форматах:**
```typescript
displayResult: {
  fraction: { num: 1, den: 2 },
  decimal: 0.5,
  currentFormat: 'fraction' | 'decimal'
}
```

#### Сценарий 3: Использование ANS

\* От меня для Яны. Если ты пока не знаешь, ANS - это последний ответ на калькуляторе, он записывается в память и может быть использован даже после удаления всего с экрана. Не важно чем кнопкой del или AC(All Clear).

```
Вычисление: 2 + 3 [=] → Результат: 5 (сохраняется в lastAnswer)

Новый ввод: [ANS] [×] 2 [=]
Engine подставляет: 5 × 2 = 10

На дисплее во время ввода: Ans × 2
После вычисления: 10
```

**ANS — это токен, который при вычислении заменяется на `lastAnswer`:**
```typescript
{ type: 'ans' }  // в expression
→ подстановка lastAnswer при evaluate()
```

#### Сценарий 4: Обработка ошибки

```
Ввод: 1 [÷] 0 [=]

1. Engine.evaluate() возвращает:
   { success: false, error: { code: 'MATH_ERROR', message: 'Math ERROR' } }

2. State обновляется:
   errorState: { code: 'MATH_ERROR', ... }

3. Display показывает экран ошибки:
   ┌──────────────────┐
   │   Math ERROR     │
   │                  │
   │ [AC] : Cancel    │
   │ [←][→]: Goto     │
   └──────────────────┘

4a. Нажатие [AC]:
    - expression = []
    - cursorPath = [0]
    - errorState = null
    - Дисплей: пустой ввод

4b. Нажатие [←] или [→]:
    - errorState = null
    - cursorPath = позиция ошибки (если известна)
    - Дисплей: 1÷0| (курсор в конце)
    - Можно редактировать
```

#### Сценарий 5: Навигация внутри сложного выражения

```
Выражение: (1 + 2/3)²

Структура:
[
  { type: 'power',
    base: [
      { type: 'parentheses',
        content: [
          { type: 'number', value: '1' },
          { type: 'operator', value: '+' },
          { type: 'fraction', numerator: [...], denominator: [...] }
        ]
      }
    ],
    exponent: [{ type: 'number', value: '2' }]
  }
]

Навигация:
cursorPath = [0, 'base', 0, 'content', 2, 'numerator', 0]  → курсор в числителе дроби
Нажать [↓] → cursorPath = [0, 'base', 0, 'content', 2, 'denominator', 0]  → в знаменателе
Нажать [→][→] → cursorPath = [0, 'exponent', 0]  → выход из скобок, вход в показатель
```

---

## 5. Раскладка кнопок

```
┌───────────────────────────────────────────────────────────┐
│                                                           │
│                       [ ДИСПЛЕЙ ]                         │
│                                                           │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [SHIFT]  [ALPHA]     [  ↑  ]       [MODE]  [ON]         │
│                     [←       →]                               │
│                       [  ↓  ]                             │
│                                                           │
│  [CALC]  [ ∫ ]          [x⁻¹]  [log▫]                   │
│                                                           │
│  [ 𝑎/𝑏 ] [ √ ]  [x²]   [x▫]    [log]   [ln]                     │
│                                                           │
│  [(－)]  [°'"]  [hyp]   [sin]   [cos]   [tan]            │
│                                                           │
│  [RCL]   [ENG]  [ ( ]   [ ) ]   [S⇔D]   [M+]             │
│                                                           │
│  [ 7 ]   [ 8 ]  [ 9 ]   [DEL]   [AC]                     │
│                                                           │
│  [ 4 ]   [ 5 ]  [ 6 ]   [ × ]   [ ÷ ]                    │
│                                                           │
│  [ 1 ]   [ 2 ]  [ 3 ]   [ + ]   [ − ]                    │
│                                                           │
│  [ 0 ]   [ . ]  [×10ˣ]  [Ans]   [ = ]                    │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

**Примечания к раскладке:**
- `log▫` и `x▫` — кнопки с полем для ввода основания/показателя степени
- `𝑎/𝑏` — ввод дроби
- `S⇔D` — переключение дробь ↔ десятичная
- `(－)` — ввод отрицательного числа
- `°'"` — градусы/минуты/секунды (неактивна в MVP)

**Для MVP активны только базовые кнопки.** Остальные (SHIFT, ALPHA, MODE, CALC, hyp, RCL, ENG, и т.д.) отрисованы, но неактивны — будут работать в следующих версиях.

---

## 6. Технический стек

### 6.1. Зависимости

| Библиотека | Версия | Назначение |
|------------|--------|------------|
| **preact** | ^10.x | UI (3KB) |
| **mathjs** | ^12.x | Функции: sin, cos, tan, log, ln, sqrt... (**только tree-shaken импорты**) |
| **decimal.js** | ^10.x | Точная арифметика (избежать 0.1+0.2≠0.3) |
| **katex** | ^0.16.x | Рендеринг формул |

\* tree-shaken = именованные импорты (если правильно помню)

> ⚠️ **Важно для MathJS:** Импортировать только нужные функции, НЕ весь пакет:
> ```typescript
> // ✅ Правильно — tree-shaking работает
> import { sin, cos, tan, log, ln, sqrt, pow } from 'mathjs';
> 
> // ❌ Неправильно — тянет весь бандл (~600KB)
> import * as math from 'mathjs';
> ```

**Разделение ответственности:**
- **decimal.js** — базовая арифметика (`+ - × ÷`), хранение чисел с высокой точностью
- **mathjs** — тригонометрия, логарифмы (работают с `number`, не с `Decimal`)
- **MathFunctions.ts** — адаптер, который объединяет оба подхода в единый интерфейс

### 6.2. Dev-зависимости

| Библиотека | Назначение |
|------------|------------|
| **vite** | Сборка и dev-сервер |
| **vitest** | Unit-тесты |
| **typescript** | Типизация |

### 6.3. Запрещено

- React (используй Preact)
- MathJax (используй KaTeX)
- Redux/MobX (достаточно useReducer)
- `import * as math from 'mathjs'` (только именованные импорты)
- Прямой вызов mathjs из Evaluator (только через MathFunctions)

### 6.4. MathFunctions.ts — адаптер математических функций

**Проблема:** `decimal.js` возвращает объекты `Decimal`, а `mathjs` ожидает и возвращает `number`. Если передать `Decimal` напрямую в `mathjs.sin()`, будет ошибка или некорректный результат.

**Решение:** Модуль `MathFunctions.ts` — единственное место, где происходит конвертация между типами. Весь остальной код работает только с `Decimal`.

```typescript
// src/core/MathFunctions.ts

import Decimal from 'decimal.js';
import { 
  sin as mjsSin, 
  cos as mjsCos, 
  tan as mjsTan,
  log as mjsLog,
  log10 as mjsLog10
} from 'mathjs';

// ══════════════════════════════════════════════════════════════
// Константы
// ══════════════════════════════════════════════════════════════

const PI = new Decimal('3.14159265358979323846');
const E = new Decimal('2.71828182845904523536');
const DEG_TO_RAD = PI.div(180);

// ══════════════════════════════════════════════════════════════
// Базовая арифметика (decimal.js — точно)
// ══════════════════════════════════════════════════════════════

export const add = (a: Decimal, b: Decimal): Decimal => a.plus(b);
export const sub = (a: Decimal, b: Decimal): Decimal => a.minus(b);
export const mul = (a: Decimal, b: Decimal): Decimal => a.times(b);
export const div = (a: Decimal, b: Decimal): Decimal => a.div(b);

// ══════════════════════════════════════════════════════════════
// Степени и корни (decimal.js — точно)
// ══════════════════════════════════════════════════════════════

export const pow = (base: Decimal, exp: Decimal): Decimal => base.pow(exp);
export const sqrt = (x: Decimal): Decimal => x.sqrt();
export const inverse = (x: Decimal): Decimal => new Decimal(1).div(x);

// ══════════════════════════════════════════════════════════════
// Тригонометрия (mathjs — потеря точности при конвертации)
// Все функции принимают ГРАДУСЫ
// ══════════════════════════════════════════════════════════════

export function sin(degrees: Decimal): Decimal {
  const radians = degrees.times(DEG_TO_RAD).toNumber();
  return new Decimal(mjsSin(radians));
}

export function cos(degrees: Decimal): Decimal {
  const radians = degrees.times(DEG_TO_RAD).toNumber();
  return new Decimal(mjsCos(radians));
}

export function tan(degrees: Decimal): Decimal {
  const radians = degrees.times(DEG_TO_RAD).toNumber();
  return new Decimal(mjsTan(radians));
}

// ══════════════════════════════════════════════════════════════
// Логарифмы (mathjs — потеря точности при конвертации)
// ══════════════════════════════════════════════════════════════

/** Десятичный логарифм (log base 10) */
export function log10(x: Decimal): Decimal {
  return new Decimal(mjsLog10(x.toNumber()));
}

/** Натуральный логарифм (ln) */
export function ln(x: Decimal): Decimal {
  return new Decimal(mjsLog(x.toNumber()));
}

/** Логарифм с произвольным основанием */
export function logBase(x: Decimal, base: Decimal): Decimal {
  return new Decimal(mjsLog(x.toNumber(), base.toNumber()));
}

// ══════════════════════════════════════════════════════════════
// Экспорт констант
// ══════════════════════════════════════════════════════════════

export { PI, E };
```

**Использование в Evaluator:**

```typescript
// src/core/Evaluator.ts
import Decimal from 'decimal.js';
import * as MathFn from './MathFunctions';

class Evaluator {
  compute(tokens: ExpressionToken[]): Result<Decimal> {
    // ...
    case 'sqrt':
      const arg = this.compute(token.radicand);
      return MathFn.sqrt(arg);  // ✅ Всё в Decimal
      
    case 'function':
      const x = this.compute(token.arg);
      switch (token.name) {
        case 'sin': return MathFn.sin(x);   // ✅ Принимает Decimal, возвращает Decimal
        case 'cos': return MathFn.cos(x);
        case 'log': return MathFn.log10(x);
        // ...
      }
  }
}
```

**Что это даёт:**
- Весь код Evaluator работает только с `Decimal` — единый тип
- Конвертация `Decimal ↔ number` изолирована в одном файле
- При добавлении новых функций (интегралы, матрицы) — расширяем только `MathFunctions.ts`
- Легко заменить mathjs на другую библиотеку без изменения Evaluator

---

## 7. Структура проекта

```
calculator/
├── src/
│   ├── core/                    # Изолированное ядро
│   │   ├── Engine.ts            # Координатор, хранит состояние
│   │   ├── Evaluator.ts         # Вычисление AST → Decimal
│   │   ├── MathFunctions.ts     # Адаптер математических функций
│   │   ├── LaTeXFormatter.ts    # Конвертация AST → LaTeX
│   │   ├── errors.ts            # Типы ошибок
│   │   ├── types.ts             # ExpressionToken, Result, CursorPath
│   │   ├── constants.ts         # Лимиты
│   │   └── index.ts
│   │
│   ├── ui/                      # UI (Preact)
│   │   ├── Calculator.tsx       # Главный компонент
│   │   ├── Display.tsx          # Natural Display (KaTeX)
│   │   ├── Keypad.tsx           # Кнопки
│   │   ├── hooks/
│   │   │   └── useCalculator.ts # Хук связи UI ↔ Engine
│   │   └── styles/
│   │       ├── calculator.css
│   │       └── themes.css
│   │
│   ├── bridge/
│   │   └── CalculatorBridge.ts  # Facade
│   │
│   ├── types.ts                 # Публичные типы
│   └── index.ts
│
├── tests/
│   ├── Engine.test.ts
│   ├── Evaluator.test.ts
│   ├── MathFunctions.test.ts
│   └── errors.test.ts
│
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## 8. Внутреннее представление

### 8.1. ExpressionToken

```typescript
type ExpressionToken = 
  // ══════════════════════════════════════════════════════════
  // Простые токены
  // ══════════════════════════════════════════════════════════
  | { type: 'number'; value: string }
  | { type: 'operator'; value: '+' | '-' | '*' | '/' }
  | { type: 'ans' }                                      // подставляется lastAnswer
  | { type: 'placeholder' }                              // пустой слот для ввода
  
  // ══════════════════════════════════════════════════════════
  // Структуры с вложенными выражениями
  // ══════════════════════════════════════════════════════════
  | { type: 'fraction'; numerator: ExpressionToken[]; denominator: ExpressionToken[] }
  | { type: 'sqrt'; radicand: ExpressionToken[] }
  | { type: 'power'; base: ExpressionToken[]; exponent: ExpressionToken[] }
  | { type: 'parentheses'; content: ExpressionToken[] }
  
  // ══════════════════════════════════════════════════════════
  // Функции
  // ══════════════════════════════════════════════════════════
  | { type: 'function'; name: 'sin' | 'cos' | 'tan' | 'log' | 'ln'; arg: ExpressionToken[] }
  | { type: 'logbase'; base: ExpressionToken[]; arg: ExpressionToken[] }
  | { type: 'inverse'; arg: ExpressionToken[] }         // x⁻¹ = 1/arg
  
  // ══════════════════════════════════════════════════════════
  // Специальные
  // ══════════════════════════════════════════════════════════
  | { type: 'neg'; arg: ExpressionToken[] }             // унарный минус (－)
  | { type: 'exp10'; exponent: ExpressionToken[] };     // ×10ˣ
```

### 8.2. Placeholder — пустой слот для ввода

Когда пользователь создаёт структуру (дробь, корень, степень), внутри неё должно быть место для ввода. Placeholder — это явный токен, обозначающий "здесь нужно ввести значение".

**Зачем нужен:**

| Проблема без placeholder | Решение с placeholder |
|--------------------------|----------------------|
| Пустой массив `radicand: []` — курсору некуда встать | `radicand: [{ type: 'placeholder' }]` — курсор на позиции 0 |
| KaTeX не знает что рисовать в пустом месте | Placeholder рендерится как `□` |
| Непонятно как детектировать незаполненное выражение | `placeholder` в дереве = `Syntax ERROR` при вычислении |

**Поведение:**

```
Действие                         Результат
────────────────────────────────────────────────────────────────
Нажать [√]                       { type: 'sqrt', radicand: [{ type: 'placeholder' }] }
                                 Дисплей: √□  (курсор внутри)
                                 
Нажать [1]                       { type: 'sqrt', radicand: [{ type: 'number', value: '1' }] }
                                 Дисплей: √1  (placeholder заменён)

Нажать [6]                       { type: 'sqrt', radicand: [{ type: 'number', value: '16' }] }
                                 Дисплей: √16

Нажать [=] с placeholder         Syntax ERROR (незаполненное поле)

DEL когда только placeholder     Удаляется вся структура (√ целиком)
```

**Пример:** создание дроби

```typescript
// После нажатия [a/b]
{
  type: 'fraction',
  numerator: [{ type: 'placeholder' }],    // ← курсор здесь
  denominator: [{ type: 'placeholder' }]
}

// После ввода "1" в числитель
{
  type: 'fraction',
  numerator: [{ type: 'number', value: '1' }],
  denominator: [{ type: 'placeholder' }]   // ← ещё не заполнено
}

// После [↓] и ввода "2" в знаменатель
{
  type: 'fraction',
  numerator: [{ type: 'number', value: '1' }],
  denominator: [{ type: 'number', value: '2' }]  // ← готово
}
```

**Пример:** выражение `1/2 + sin(30)`
```typescript
[
  { type: 'fraction', 
    numerator: [{ type: 'number', value: '1' }], 
    denominator: [{ type: 'number', value: '2' }] 
  },
  { type: 'operator', value: '+' },
  { type: 'function', 
    name: 'sin',
    arg: [{ type: 'number', value: '30' }] 
  }
]
```

**Пример:** выражение `-5 × 10³`
```typescript
[
  { type: 'neg', arg: [{ type: 'number', value: '5' }] },
  { type: 'operator', value: '*' },
  { type: 'exp10', exponent: [{ type: 'number', value: '3' }] }
]
```

### 8.3. Позиция курсора (CursorPath)

Поскольку `ExpressionToken` — рекурсивная структура, простой `number` не описывает позицию курсора внутри вложенных структур.

```typescript
/**
 * Путь к позиции курсора в дереве токенов.
 * 
 * Пример: курсор в знаменателе дроби на позиции 1
 * expression = [{ type: 'fraction', numerator: [...], denominator: [5, |, 6] }]
 * cursorPath = [0, 'denominator', 1]
 *               │       │         └── позиция внутри denominator
 *               │       └── поле структуры
 *               └── индекс токена в корневом массиве
 */
type CursorPath = (number | string)[];

// Примеры:
// [3]                    — после 3-го токена на верхнем уровне
// [0, 'numerator', 0]    — внутри числителя первой дроби, позиция 0
// [2, 'arg', 1]          — внутри аргумента функции, позиция 1
// [1, 'exponent', 0]     — внутри показателя степени
```

**Навигация курсора:**

| Кнопка | Поведение |
|--------|-----------|
| `→` | Следующая позиция. Если в конце структуры — выход вправо |
| `←` | Предыдущая позиция. Если в начале — выход влево |
| `↓` | Вход в нижнюю часть структуры (числитель → знаменатель) |
| `↑` | Вход в верхнюю часть структуры (знаменатель → числитель, основание → показатель) |

---

> ⚠️ **Важно: CursorPath — сложная часть реализации**
> 
> Навигация и редактирование курсора в древовидной структуре — одно из самых "багоопасных" мест в подобных виджетах. При вставке/удалении токенов индексы в `CursorPath` могут "сломаться".
> 
> **Пример проблемы:**
> ```
> До вставки:    [A, B, C]     cursorPath = [2] (перед C)
> Вставили X:    [X, A, B, C]  cursorPath = [2] теперь указывает на B!
> ```
> 
> **Рекомендации:**
> 
> 1. **Тщательное тестирование** — покройте все кейсы навигации unit-тестами
> 
> 2. **Вставка/удаление** — при изменении массива токенов обновляйте `cursorPath`:
>    - Вставка перед курсором → инкремент последнего индекса
>    - Удаление перед курсором → декремент последнего индекса
> 
> 3. **Изучите дополнительные материалы:**
>    - **Zipper** — структура данных для навигации по деревьям с "фокусом". Позволяет эффективно перемещаться и редактировать без пересчёта индексов. Статья: "Huet's Zipper"
>    - **Persistent Data Structures** — иммутабельные структуры, упрощающие отмену/повтор
>    - **Cursor-based editing** — подходы в текстовых редакторах (ProseMirror, Slate.js)
> 
> 4. **Альтернативный подход** — вместо массива индексов можно использовать уникальные `id` для каждого токена. Тогда `cursorPath` становится `cursorTokenId` + позиция внутри токена.

---

### 8.4. CalculatorState

```typescript
interface CalculatorState {
  /** Текущее выражение как дерево токенов */
  expression: ExpressionToken[];
  
  /** Путь к позиции курсора */
  cursorPath: CursorPath;
  
  /** Последний результат для ANS (null если ещё не было вычислений) */
  lastAnswer: CalculationValue | null;
  
  /** История вычислений */
  history: HistoryEntry[];
  
  /** Индекс в истории (-1 = новый ввод, 0+ = просмотр истории) */
  historyIndex: number;
  
  /** Текущая ошибка (null если нет ошибки) */
  errorState: CalculatorError | null;
  
  /** Результат последнего вычисления для отображения */
  displayResult: DisplayResult | null;
}

/** Запись в истории вычислений */
interface HistoryEntry {
  /** Выражение (копия токенов) */
  expression: ExpressionToken[];
  /** Результат как строка */
  result: string;
  /** LaTeX представление результата */
  resultLatex: string;
  /** Время вычисления (timestamp) */
  timestamp: number;
}

/** Результат для отображения на дисплее */
interface DisplayResult {
  /** Значение как строка: "0.833..." или "5/6" */
  value: string;
  /** LaTeX для рендеринга */
  latex: string;
}

/** Внутреннее представление значения */
type CalculationValue = 
  | { type: 'number'; value: Decimal }
  | { type: 'fraction'; numerator: Decimal; denominator: Decimal };
```

### 8.5. Константы

```typescript
// src/core/constants.ts

/** Максимальное количество записей в истории */
export const MAX_HISTORY_SIZE = 20;

/** Максимальная глубина вложенности (для Stack ERROR) */
export const MAX_STACK_DEPTH = 24;

/** Точность вычислений decimal.js */
export const DECIMAL_PRECISION = 15;

/** Границы для Range ERROR */
export const NUMERIC_LIMITS = {
  MAX_VALUE: 9.999999999e99,
  MIN_VALUE: 1e-99,
  MAX_DISPLAY_DIGITS: 10
};

/** Максимальная длина выражения (токенов) */
export const MAX_EXPRESSION_LENGTH = 99;
```

---

## 9. Требования к изоляции

> Подробнее о потоке данных и связях — см. раздел 2.

### Core НЕ должен:

```typescript
// ❌ Импортировать что-либо из UI
import { Display } from '../ui/Display';
import { h } from 'preact';

// ❌ Обращаться к DOM
document.getElementById('display');
window.localStorage;

// ❌ Знать о внешнем мире
fetch('/api/...');
whiteboard.insertLatex();
```

### Core ДОЛЖЕН:

```typescript
// ✅ Работать только с данными
export class Engine {
  private state: CalculatorState;
  private evaluator: Evaluator;
  private formatter: LaTeXFormatter;
  
  // ✅ Принимать callbacks, не зная кто их передал
  constructor(
    private onStateChange?: (state: CalculatorState) => void,
    private onResult?: (result: CalculationResult) => void
  ) {}
  
  // ✅ Возвращать чистые данные
  pressKey(key: KeyIdentifier): void {
    // обновить state
    this.onStateChange?.(this.state);
  }
}
```

### Проверка изоляции:

```bash
# Core не должен иметь импортов из ui/
grep -r "from.*ui" src/core/  # должен быть пустой

# Core не должен использовать DOM API
grep -r "document\." src/core/  # должен быть пустой
grep -r "window\." src/core/    # должен быть пустой
```

---

## 10. UI требования

### 10.1. Дисплей

```
┌────────────────────────────────────────┐
│                                        │  ← область выражения
│         1    √3                        │     (KaTeX рендер)
│         ─ + ─                          │
│         2                              │
├────────────────────────────────────────┤
│  = 2.232050808...                      │  ← область результата
└────────────────────────────────────────┘
```

**При ошибке:**
```
┌────────────────────────────────────────┐
│                                        │
│           Math ERROR                   │
│                                        │
│      [AC] : Cancel                     │
│      [←][→]: Goto                      │
│                                        │
└────────────────────────────────────────┘
```

- `[AC] : Cancel` — очистить и начать заново
- `[←][→]: Goto` — вернуться к выражению, курсор встанет в позицию ошибки

**Типы ошибок:**
- `Math ERROR` — деление на 0, √(-1), ln(0)
- `Syntax ERROR` — неправильная структура выражения
- `Stack ERROR` — слишком глубокая вложенность
- `Range ERROR` — результат слишком большой/маленький

### 10.2. Темизация

```css
:root {
  --calc-bg: #ffffff;
  --calc-display-bg: #f5f5f5;
  --calc-button-bg: #e8e8e8;
  --calc-button-text: #333333;
  --calc-accent: #4a90d9;
  --calc-error: #d32f2f;
}

[data-theme="dark"] {
  --calc-bg: #1a1a2e;
  --calc-display-bg: #16213e;
  --calc-button-bg: #0f3460;
  --calc-button-text: #e0e0e0;
  --calc-accent: #e94560;
  --calc-error: #ff6b6b;
}
```

### 10.3. Размеры

- По умолчанию: 300×450 px 
- Минимум: 250×380 px
- Должен корректно масштабироваться \*Можно пока забить, что бы если растягиваешь оставалось корректное соотношение сторон

---

## 11. Тестирование

### 11.1. Обязательные тесты

```typescript
describe('Engine', () => {
  it('pressKey добавляет токен в expression');
  it('pressKey обновляет cursorPath');
  it('pressKey вызывает onStateChange');
  it('evaluate вызывает onResult');
  it('AC сбрасывает состояние');
  it('DEL удаляет токен перед курсором');
});

describe('Evaluator', () => {
  // Базовая арифметика
  it('2+2 = 4');
  it('0.1+0.2 = 0.3');      // ✓ точная арифметика, НЕ 0.30000000000000004
  it('1/3 = 0.333...');     // точное деление
  it('2+3*4 = 14');         // приоритет операций
  
  // Дроби
  it('1/2 + 1/3 = 5/6');
  it('S⇔D переключает 0.5 ↔ 1/2');
  
  // Степени и корни
  it('2^10 = 1024');
  it('√16 = 4');
  it('5^(-1) = 0.2');  // x⁻¹
  
  // Логарифмы
  it('log(100) = 2');
  it('ln(e) = 1');
  it('log₂(8) = 3');  // log с основанием
  
  // Тригонометрия (в градусах)
  it('sin(30) = 0.5');
  it('cos(60) = 0.5');
  it('tan(45) = 1');
  
  // Placeholder
  it('выражение с placeholder → Syntax ERROR');
  it('√[placeholder] при evaluate() → Syntax ERROR');
  
  // Ошибки
  it('1/0 → Math ERROR');
  it('√(-1) → Math ERROR');
  it('ln(0) → Math ERROR');
});

describe('MathFunctions', () => {
  it('sin(30°) = 0.5');
  it('cos(60°) = 0.5');
  it('tan(45°) = 1');
  it('log10(100) = 2');
  it('ln(e) ≈ 1');
  it('sqrt(16) = 4');
  it('pow(2, 10) = 1024');
  it('все функции принимают и возвращают Decimal');
});

describe('Placeholder', () => {
  it('нажатие √ создаёт sqrt с placeholder внутри');
  it('нажатие a/b создаёт fraction с двумя placeholder');
  it('ввод числа заменяет placeholder на number');
  it('DEL на единственном placeholder удаляет родительскую структуру');
  it('placeholder рендерится как □ в LaTeX');
});

describe('Cursor Navigation', () => {
  it('→ перемещает курсор вправо');
  it('← перемещает курсор влево');
  it('↓ входит в знаменатель дроби');
  it('↑ входит в числитель дроби');
  it('↑ из основания входит в показатель степени');
  it('→ в конце структуры выходит из неё');
  it('cursorPath корректно обновляется при навигации');
  it('cursorPath корректно обновляется при вставке токена');
  it('cursorPath корректно обновляется при удалении токена');
});

describe('ANS', () => {
  it('ANS вставляет токен { type: "ans" }');
  it('при evaluate() ANS заменяется на lastAnswer');
  it('ANS после AC возвращает 0 или ошибку');
});

describe('S⇔D', () => {
  it('переключает результат дробь → десятичная');
  it('переключает результат десятичная → дробь');
  it('не влияет на выражение (только на результат)');
});

describe('History', () => {
  it('↑ загружает предыдущее вычисление');
  it('↓ загружает следующее или новый ввод');
  it('история ограничена MAX_HISTORY_SIZE');
});
```

### 11.2. Покрытие

Core: минимум 80%

---

## 12. Критерии готовности MVP

1. **Базовый функционал работает:**
   - Арифметика: `+` `−` `×` `÷`
   - Скобки: `(` `)`
   - Степени: `x²`, `x▫`, `x⁻¹`
   - Корни: `√`
   - Дроби: `𝑎/𝑏`, `S⇔D`
   - Логарифмы: `log`, `ln`, `log▫`
   - Тригонометрия: `sin`, `cos`, `tan`
   - Специальные: `(－)`, `×10ˣ`, `Ans`

2. **Natural Display:**
   - Дроби с горизонтальной чертой
   - Степени как верхний индекс
   - Корни со знаком √
   - Функции с аргументом в скобках

3. **Навигация:**
   - Стрелки `← → ↑ ↓`
   - Вход/выход из структур (числитель↔знаменатель, основание↔показатель)

4. **Ошибки:**
   - MATH_ERROR, SYNTAX_ERROR корректно показываются
   - AC сбрасывает, ← возвращает к редактированию

5. **Неактивные кнопки:**
   - SHIFT, ALPHA, MODE, ON, CALC, ∫, hyp, RCL, ENG, M+, °'" — отрисованы, но заблокированы
   - При нажатии — ничего не происходит (или тултип "Coming soon")

6. **API:**
   - `pressKey()` работает для всех активных кнопок
   - `onStateChange` вызывается при каждом изменении (для UI)
   - `onResult` вызывается при нажатии `=` (для внешнего мира)
   - Результат содержит expression + value в LaTeX

7. **Темы:**
   - Light и dark работают

8. **Тесты:**
   - Coverage ≥ 80% для Core

---

## 13. Демонстрация

Standalone HTML-страница с работающим калькулятором для тестирования без whiteboard.

---

## 14. Что дальше (не MVP)

После успешного MVP можно добавлять:
1. **Поддержка физической клавиатуры** — маппинг клавиш на `pressKey()` (~50 строк кода)
2. Обратные тригонометрические (sin⁻¹, cos⁻¹, tan⁻¹) — через SHIFT
3. Гиперболические функции (sinh, cosh, tanh) — через hyp
4. Память (M+, RCL)
5. SETUP меню (Deg/Rad, Fix/Sci/Norm)
6. Модификаторы SHIFT/ALPHA (разблокировка всех функций)
7. CALC, интегрирование (∫)
8. Другие режимы (CMPLX, STAT, EQN, MATRIX, VECTOR)
9. Синхронизация между устройствами
