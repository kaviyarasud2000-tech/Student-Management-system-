# Student-Management-system-

#include <iostream>
#include <fstream>
#include <vector>
#include <string>
using namespace std;

struct Student {
    int id;
    string name;
    int age;
    string department;
    float marks;
};

// Read student records from file
vector<Student> loadStudents() {
    vector<Student> students;
    ifstream file("students.txt");
    Student s;
    while (file >> s.id) {
        file.ignore();
        getline(file, s.name, '|');
        file >> s.age;
        file.ignore();
        getline(file, s.department, '|');
        file >> s.marks;
        students.push_back(s);
    }
    file.close();
    return students;
}
// Save records into file
void saveStudents(vector<Student> students) {
    ofstream file("students.txt");
    for (Student s : students) {
        file << s.id << endl;
        file << s.name << "|";
        file << s.age << endl;
        file << s.department << "|";
        file << s.marks << endl;
    }
    file.close();
}
// Add student
void addStudent() {
    vector<Student> students = loadStudents();
    Student s;
    cout << "Enter Student ID: ";
    cin >> s.id;
    for (Student x : students) {
        if (x.id == s.id) {
            cout << "Student ID already exists!\n";
            return;
        }
    }
    cin.ignore();
    cout << "Enter Name: ";
    getline(cin, s.name);
    cout << "Enter Age: ";
    cin >> s.age;
    cin.ignore();
    cout << "Enter Department: ";
    getline(cin, s.department);
    cout << "Enter Marks: ";
    cin >> s.marks;
    students.push_back(s);
    saveStudents(students);
    cout << "Student added successfully!\n";
}

// Display students
void displayStudents() {
    vector<Student> students = loadStudents();
    if (students.empty()) {
        cout << "No student records found!\n";
        return;
    }
    for (Student s : students) {
        cout << "\nStudent ID: " << s.id;
        cout << "\nName: " << s.name;
        cout << "\nAge: " << s.age;
        cout << "\nDepartment: " << s.department;
        cout << "\nMarks: " << s.marks << endl;
    }
}

// Search student
void searchStudent() {
    vector<Student> students =  loadStudents();
    int id;
    bool found = false;
    cout << "Enter Student ID: ";
    cin >> id;
    for (Student s : students) {
        if (s.id == id) {
            cout << "\nName: " << s.name;
            cout << "\nAge: " << s.age;
            cout << "\nDepartment: " << s.department;
            cout << "\nMarks: " << s.marks << endl;
            found = true;
            break;
        }
    }
    if (!found)
        cout << "Student not found!\n";
}
// Update student
void updateStudent() {
    vector<Student> students = loadStudents();
    int id;
    bool found = false;
    cout << "Enter Student ID to update: ";
    cin >> id;
    for (Student &s : students) {
        if (s.id == id) {
            cin.ignore();
            cout << "Enter New Name: ";
            getline(cin, s.name);
            cout << "Enter New Age: ";
            cin >> s.age;
            cin.ignore();
            cout << "Enter New Department: ";
            getline(cin, s.department);
            cout << "Enter New Marks: ";
            cin >> s.marks;
            found = true;
            break;
        }
    }
    if (found) {
        saveStudents(students);
        cout << "Student updated successfully!\n";
    } else {
        cout << "Student not found!\n";
    }
}

// Delete student
void deleteStudent() {
    vector<Student> students = loadStudents();
    int id;
    bool found = false;
    cout << "Enter Student ID to delete: ";
    cin >> id;
    for (int i = 0; i < students.size(); i++) {
        if (students[i].id == id) { students.erase(students.begin() + i);
            found = true;
            break;
        }
    }
    if (found) {
        saveStudents(students);
        cout << "Student deleted successfully!\n";
    } else {
        cout << "Student not found!\n";
    }
}

// Main function
int main() {
    int choice;
    do {
        cout << "\n===== STUDENT MANAGEMENT SYSTEM =====";
        cout << "\n1. Add Student";
        cout << "\n2. Display Students";
        cout << "\n3. Search Student";
        cout << "\n4. Update Student";
        cout << "\n5. Delete Student";
        cout << "\n6. Exit";
        cout << "\n\nEnter your choice: ";
        cin >> choice;
        switch (choice) {
            case 1:
                addStudent();
                break;
            case 2:
                displayStudents();
                break;
            case 3:
                searchStudent();
                break;
            case 4:
                updateStudent();
                break;
            case 5:
                deleteStudent();
                break;
            case 6:
                cout << "Thank you!\n";
                break;
            default:
                cout << "Invalid choice!\n";
        }
    } while (choice != 6);
    return 0;
}
