# ExpenseFlow 💰

A powerful and intuitive personal finance manager built with Flutter. Take control of your money by tracking expenses, analyzing spending patterns with beautiful charts, and exporting your data for deeper analysis—all stored securely on your device.

## ✨ Features

-   **💸 Transaction Tracking:** Add, edit, and categorize income and expenses with ease.
-   **📊 Interactive Charts:** Visualize your financial data with beautiful pie and line charts powered by `fl_chart`.
-   **📤 Data Export:** Generate CSV reports of your transactions and share them using the `share_plus` plugin.
-   **💾 Offline-First:** Your data is stored locally using `Hive`, a lightweight and blazing-fast database, ensuring full functionality without an internet connection.
-   **🎨 Custom UI:** Features a custom design with dedicated fonts (`Jost`, `JosefinSans`, `RobotoMono`, `ProtestGuerrilla`) for a unique aesthetic.

## 🛠️ Tech Stack & Dependencies

This project leverages the power of the following packages:

-   **Framework:** [Flutter](https://flutter.dev/)
-   **Database:** [Hive](https://pub.dev/packages/hive) - for fast, local data persistence.
-   **Charts:** [fl_chart](https://pub.dev/packages/fl_chart) - for interactive and customizable charts.
-   **File Handling:** [file_picker](https://pub.dev/packages/file_picker) & [csv](https://pub.dev/packages/csv) - for importing and exporting data.
-   **Utilities:** [intl](https://pub.dev/packages/intl) for date formatting, [clipboard](https://pub.dev/packages/clipboard), and [permission_handler](https://pub.dev/packages/permission_handler).

### Prerequisites

-   Flutter SDK (version 3.0.0 or higher)
-   Dart SDK (version 2.17.0 or higher)
-   An IDE (Android Studio, VS Code) with the Flutter plugin installed.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hariraja-07/expense_flow.git 
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd expenseflow
    ```
3.  **Get the Flutter packages:**
    ```bash
    flutter pub get
    ```
4.  **Run the application:**
    ```bash
    flutter run
    ```

