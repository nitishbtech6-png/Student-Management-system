#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
using namespace std;

class Student {
public:
    int rollNo;
    string name;
    int age;
    string course;

    void addStudent();
    void displayStudents();
    void searchStudent();
    void updateStudent();
    void deleteStudent();
};

void Student::addStudent() {
    ofstream file("students.txt", ios::app);

    cout << "\nEnter Roll Number: ";
    cin >> rollNo;
    cin.ignore();

    cout << "Enter Name: ";
    getline(cin, name);

    cout << "Enter Age: ";
    cin >> age;
    cin.ignore();

    cout << "Enter Course: ";
    getline(cin, course);

    file << rollNo << "," << name << "," << age << "," << course << endl;
    file.close();

    cout << "\nStudent Record Added Successfully!\n";
}

void Student::displayStudents() {
    ifstream file("students.txt");
    string line;

    cout << "\n----- STUDENT RECORDS -----\n";

    while (getline(file, line)) {
        stringstream ss(line);
        string roll, name, age, course;

        getline(ss, roll, ',');
        getline(ss, name, ',');
        getline(ss, age, ',');
        getline(ss, course, ',');

        cout << "Roll No : " << roll << endl;
        cout << "Name    : " << name << endl;
        cout << "Age     : " << age << endl;
        cout << "Course  : " << course << endl;
        cout << "--------------------------\n";
    }

    file.close();
}

void Student::searchStudent() {
    int searchRoll;
    bool found = false;

    cout << "\nEnter Roll Number to Search: ";
    cin >> searchRoll;

    ifstream file("students.txt");
    string line;

    while (getline(file, line)) {
        stringstream ss(line);
        string roll, name, age, course;

        getline(ss, roll, ',');
        getline(ss, name, ',');
        getline(ss, age, ',');
        getline(ss, course, ',');

        if (stoi(roll) == searchRoll) {
            cout << "\nStudent Found!\n";
            cout << "Roll No : " << roll << endl;
            cout << "Name    : " << name << endl;
            cout << "Age     : " << age << endl;
            cout << "Course  : " << course << endl;
            found = true;
            break;
        }
    }

    file.close();

    if (!found)
        cout << "\nStudent Not Found!\n";
}

void Student::updateStudent() {
    int updateRoll;
    bool found = false;

    cout << "\nEnter Roll Number to Update: ";
    cin >> updateRoll;
    cin.ignore();

    ifstream file("students.txt");
    ofstream temp("temp.txt");

    string line;

    while (getline(file, line)) {
        stringstream ss(line);
        string roll, name, age, course;

        getline(ss, roll, ',');
        getline(ss, name, ',');
        getline(ss, age, ',');
        getline(ss, course, ',');

        if (stoi(roll) == updateRoll) {
            found = true;

            cout << "Enter New Name: ";
            getline(cin, name);

            cout << "Enter New Age: ";
            cin >> age;
            cin.ignore();

            cout << "Enter New Course: ";
            getline(cin, course);

            temp << roll << "," << name << "," << age << "," << course << endl;
        }
        else {
            temp << line << endl;
        }
    }

    file.close();
    temp.close();

    remove("students.txt");
    rename("temp.txt", "students.txt");

    if (found)
        cout << "\nRecord Updated Successfully!\n";
    else
        cout << "\nStudent Not Found!\n";
}

void Student::deleteStudent() {
    int deleteRoll;
    bool found = false;

    cout << "\nEnter Roll Number to Delete: ";
    cin >> deleteRoll;

    ifstream file("students.txt");
    ofstream temp("temp.txt");

    string line;

    while (getline(file, line)) {
        stringstream ss(line);
        string roll;

        getline(ss, roll, ',');

        if (stoi(roll) == deleteRoll) {
            found = true;
            continue;
        }

        temp << line << endl;
    }

    file.close();
    temp.close();

    remove("students.txt");
    rename("temp.txt", "students.txt");

    if (found)
        cout << "\nRecord Deleted Successfully!\n";
    else
        cout << "\nStudent Not Found!\n";
}

int main() {
    Student s;
    int choice;

    do {
        cout << "\n====================================";
        cout << "\n STUDENT MANAGEMENT SYSTEM";
        cout << "\n====================================";
        cout << "\n1. Add Student";
        cout << "\n2. Display All Students";
        cout << "\n3. Search Student";
        cout << "\n4. Update Student";
        cout << "\n5. Delete Student";
        cout << "\n6. Exit";
        cout << "\nEnter Choice: ";
        cin >> choice;

        switch (choice) {
        case 1:
            s.addStudent();
            break;
        case 2:
            s.displayStudents();
            break;
        case 3:
            s.searchStudent();
            break;
        case 4:
            s.updateStudent();
            break;
        case 5:
            s.deleteStudent();
            break;
        case 6:
            cout << "\nThank You!\n";
            break;
        default:
            cout << "\nInvalid Choice!\n";
        }

    } while (choice != 6);

    return 0;
}
