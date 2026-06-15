# TodoRails

TodoRails is a robust, full-stack task management application built to help users organize their daily activities efficiently. **This project was developed as part of the Coursera Amazon Java Full Stack program, which I have successfully completed.** It features a responsive, mobile-friendly interface and secure user authentication.

## 🚀 Features

*   **Secure Authentication:** Full user registration, login, and secure session management.
*   **Personalized Dashboard:** A centralized, user-specific dashboard to track ongoing and completed tasks.
*   **Task Management:** Complete CRUD functionality—users can effortlessly add, view, edit, and track their tasks.
*   **Profile Management:** Built-in functionality for users to securely change their passwords and update profile details.
*   **Mobile-Friendly UI:** A clean, responsive design that works seamlessly across desktop and mobile devices.

## 🛠️ Tech Stack

*   **Backend:** Java, Spring Boot
*   **Build Tool:** Maven
*   **Frontend:** HTML5, CSS3, JavaScript (with Thymeleaf templating)
*   **Database Integration:** Spring Data JPA / SQL

## 📁 Project Structure

*   `src/main/java/org/todo/todorails/controller/`: Handles the application's web requests, including `AuthController`, `TaskController`, and `ProfileController`.
*   `src/main/java/org/todo/todorails/model/`: Contains the core data structures, specifically the `User` and `Task` models.
*   `src/main/java/org/todo/todorails/service/`: Manages the business logic for users and tasks.
*   `src/main/java/org/todo/todorails/repository/`: Handles database operations via `UserRepository` and `TaskRepository`.
*   `src/main/resources/templates/`: Stores the HTML views (`dashboard.html`, `addtask.html`, `login.html`, etc.).
*   `src/main/resources/static/`: Contains the static assets like CSS stylesheets, JavaScript files, and application images.

## 💻 Getting Started

### Prerequisites
*   Java Development Kit (JDK) installed on your system.
*   Maven installed (or you can use the included Maven wrapper).

### Installation & Setup

1.  **Clone the repository:**
```bash
    git clone [https://github.com/YOUR_USERNAME/todorails.git](https://github.com/YOUR_USERNAME/todorails.git)
    cd todorails
    ```

2.  **Configure the Database:**
    Update the `src/main/resources/application.properties` file with your specific database credentials.

3.  **Build and Run the Application:**
    Using the included Maven wrapper, run the following command in your terminal:
```bash
    ./mvnw spring-boot:run
    ```
    *(If you are on Windows, use `mvnw.cmd spring-boot:run`)*

4.  **Access the Application:**
    Open your web browser and navigate to `http://localhost:8080` (or your configured port).

##📄 License
This project is open-source and available under the terms of the MIT License.
