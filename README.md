# ✅ Todo List App (Flutter + Provider)

A simple **Todo List App** built with Flutter.  
This project is created to fulfill the **minimum technical requirements**:  
- `MaterialApp` + `Navigator` (2 screens: Home & Add Todo).  
- Small data model (`Todo`).  
- State management using **Provider**.  
- At least 1 custom widget (`TodoItem`).  
- List rendering with `ListView`.  
- Separated file structure (`main.dart`, `models/`, `widgets/`, `providers/`).  
- Small validation (cannot add empty todo).

---

## 📂 Project Structure
```
lib/
├── main.dart
├── models/
│   └── todo.dart
├── providers/
│   └── todo_provider.dart
└── widgets/
    └── todo_item.dart
```

---

## 🚀 Features
- Add new todo (with validation, cannot be empty).  
- Display list of todos.  
- Mark todo as **done/undone** (with strikethrough style).  
- State management handled by **Provider**.  

---

## 🛠️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/Rivanorzk/todo_list_flutter
   ```
2. Go to project folder:
   ```bash
   cd todo_list_flutter
   ```
3. Get dependencies:
   ```bash
   flutter pub get
   ```
4. Run the app:
   ```bash
   flutter run
   ```

---

## 📖 Tech Stack
- [Flutter](https://flutter.dev/)  
- [Provider](https://pub.dev/packages/provider)  

---

## ✨ Example
### Add Todo
- Tap **`+`** button.  
- Enter todo title.  
- Tap **Save** → New todo will appear on list.  

### Toggle Todo
- Tap checkbox → todo will be marked as done/undone.  

---

## 📜 License
This project is licensed under the MIT License.  
