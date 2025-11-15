# data_playground

Scaffold project based on the uploaded module *Modul_Flutter_Persistensi_Data_CRUD.pdf*.
Contains 5 tabs: Prefs, File, sqflite, Floor, API (placeholder).

How to run:
1. Install Flutter on your machine.
2. Open this folder in VS Code or Android Studio.
3. Run `flutter pub get`.
4. For Floor code generation: run `flutter pub run build_runner build` (optional — generated file 'app_database.g.dart' is not included).
5. Run on device/emulator: `flutter run`.

Notes:
- This scaffold contains core files. You may need to run code generation for Floor & Retrofit if you use those parts.
- assets/db/tasks.db is not included; the sqflite helper will create the DB on first run.
