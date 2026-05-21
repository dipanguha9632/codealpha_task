#include <iostream>
#include <vector>
#include <fstream>
using namespace std;

class Task {
public:
    string title;
    string category;
    bool completed;

    Task(string t, string cat, bool c = false) {
        title = t;
        category = cat;
        completed = c;
    }
};

void loadTasks(vector<Task> &tasks) {
    ifstream file("tasks.txt");
    string title, category;
    int status;

    while (getline(file, title, '|')) {
        getline(file, category, '|');
        file >> status;
        file.ignore();

        tasks.push_back(Task(title, category, status));
    }

    file.close();
}

void saveTasks(vector<Task> &tasks) {
    ofstream file("tasks.txt");

    for (auto &task : tasks) {
        file << task.title << "|"
             << task.category << "|"
             << task.completed << endl;
    }

    file.close();
}

void addTask(vector<Task> &tasks) {
    string title, category;

    cin.ignore();

    cout << "Enter task: ";
    getline(cin, title);

    cout << "Enter category (Work/Study/Personal/etc): ";
    getline(cin, category);

    tasks.push_back(Task(title, category));

    cout << "Task added successfully!\n";
}

void viewTasks(vector<Task> &tasks) {
    if (tasks.empty()) {
        cout << "No tasks available.\n";
        return;
    }

    cout << "\n----- Pending Tasks -----\n";

    for (int i = 0; i < tasks.size(); i++) {
        if (!tasks[i].completed) {
            cout << i + 1 << ". "
                 << tasks[i].title
                 << " ["
                 << tasks[i].category
                 << "]\n";
        }
    }

    cout << "\n----- Completed Tasks -----\n";

    for (int i = 0; i < tasks.size(); i++) {
        if (tasks[i].completed) {
            cout << i + 1 << ". "
                 << tasks[i].title
                 << " ["
                 << tasks[i].category
                 << "]\n";
        }
    }
}

void markCompleted(vector<Task> &tasks) {
    int index;

    cout << "Enter task number to mark as completed: ";
    cin >> index;

    if (index < 1 || index > tasks.size()) {
        cout << "Invalid task number!\n";
        return;
    }

    tasks[index - 1].completed = true;

    cout << "Task marked as completed!\n";
}

int main() {
    vector<Task> tasks;
    int choice;

    loadTasks(tasks);

    do {
        cout << "\n===== TO-DO LIST MENU =====\n";
        cout << "1. Add Task\n";
        cout << "2. View Tasks\n";
        cout << "3. Mark Task as Completed\n";
        cout << "4. Exit\n";
        cout << "Enter your choice: ";

        cin >> choice;

        switch (choice) {
            case 1:
                addTask(tasks);
                break;

            case 2:
                viewTasks(tasks);
                break;

            case 3:
                markCompleted(tasks);
                break;

            case 4:
                saveTasks(tasks);
                cout << "Tasks saved. Exiting...\n";
                break;

            default:
                cout << "Invalid choice! Try again.\n";
        }

    } while (choice != 4);

    return 0;
}
