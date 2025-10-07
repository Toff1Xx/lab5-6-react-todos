# Lab 5-6: React Design Patterns - Todo List App

![Діаграма компонентів](src/assets/Diagram.png)

## Опис компонентів

**App.jsx**  
- Головний компонент додатку.  
- Підключає глобальні стилі `main.css`.  
- Рендерить `TodoList`.

**TodoList.jsx**  
- Контейнер для списку задач.  
- Використовує кастомний хук `useTodos` для:  
  - отримання даних з API,  
  - додавання/видалення/редагування задач,  
  - пошук і пагінація.  
- Рендерить дочірні компоненти:
  - `SearchBar` — поле пошуку
  - `AddTodoForm` — форма додавання задач
  - `PaginationControls` — керування сторінками
  - `TodoItem` — окремий елемент списку

**TodoItem.jsx**  
- Відповідає за відображення окремої задачі.  
- Містить чекбокс для завершення, кнопку редагування та видалення.  
- Підтримує inline редагування назви задачі.

**useTodos.js**  
- Кастомний хук для бізнес-логіки:  
  - стан задач,  
  - обробка подій (додавання, редагування, видалення),  
  - пошук і пагінація

**main.css**  
- Глобальні стилі для всіх компонентів.  
- Кольори, відступи, анімації та зовнішній вигляд елементів.

---

## Data Flow

- Дані (`todos`, `isLoading`, `error`) передаються зверху вниз через пропси.  
- Події (`onToggle`, `onDelete`, `onEdit`) піднімаються вгору до `useTodos`.  
- Пошук і пагінація керуються через функції `setSearchTerm`, `goToNextPage`, `goToPrevPage`.

---

## Реалізовані функції

- **Search**: динамічне фільтрування задач за назвою (client-side).  
- **Pagination**: кнопки "Previous"/"Next" з відключенням на крайніх сторінках.  
- **Edit Todo**: inline редагування назви задачі з підтвердженням через Enter або кнопку "Save".  
- **Optimistic Updates**: UI оновлюється одразу при зміні стану, навіть до відповіді API.  
- **Partial API Requests**: запити тільки для поточної сторінки.

---

## Використані патерни React

1. Container / Presentational Components  
2. Custom Hook Pattern (`useTodos`)  
3. Unidirectional Data Flow  
4. Optimistic UI Updates  
5. Controlled Components (input, textarea)

---

## Запуск проекту

```bash
npm install
npm run dev
